```css

html {
  min-height: 100% !important;
}

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}

body {
  background-color: #23272F !important;
  background-image: radial-gradient(60em 36em at 50% -10em, rgba(242, 185, 107, 0.09), rgba(242, 185, 107, 0) 64%),
    radial-gradient(44em 30em at 50% 0, rgba(120, 136, 168, 0.14), rgba(120, 136, 168, 0) 70%),
    linear-gradient(180deg, rgba(16, 18, 24, 0) 0%, rgba(16, 18, 24, 0.9) 100%) !important;
  color: #E9E2D0 !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
.wrapper,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .userstuff,
#outer .toggled,
#outer .dynamic,
#outer .expandable,
#outer .thread,
#outer .even,
#outer .odd,
#outer .own,
#outer .system,
#outer .splash,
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
#outer .own,
#outer .splash {
  background-color: transparent !important;
  box-shadow: none !important;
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
h4.viewed {
  background: transparent !important;
  background-image: none !important;
}

::selection {
  background: rgba(242, 185, 107, 0.85) !important;
  color: #23272F !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 1px dashed rgba(242, 185, 107, 0.8) !important;
  outline-offset: 2px !important;
}

#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main .error:empty,
#outer .LV_validation_message:empty {
  display: none !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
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
#outer input,
#outer textarea,
#outer select,
#outer button,
#outer option,
#outer optgroup {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
}

h1,
h2,
h3,
#outer #main h1,
#outer #main h2,
#outer #main h3,
#outer #main fieldset legend {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  color: #E9E2D0;
}

h4,
h5,
h6,
.heading {
  color: #E9E2D0;
}

#outer #main h2,
#outer #main h2.heading,
#outer #main > h2.heading,
#outer #main .wrapper > h2.heading {
  display: block !important;
}

#outer #main > h2.heading,
#outer #main > .wrapper > h2.heading,
#outer #main h2.heading {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.9em !important;
  font-weight: normal !important;
  line-height: 1.25 !important;
  text-align: center !important;
  color: #F2EBD9 !important;
  margin: 1.2em 0 1.6em !important;
  clear: both !important;
  overflow-wrap: anywhere !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  color: #F7CD92 !important;
  border: none !important;
  background: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main > h3.heading,
#outer #main .wrapper > h3.heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > .heading {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.35em !important;
  font-weight: normal !important;
  color: #F2EBD9 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding: 0 0 0.35em !important;
  margin: 2em 0 1em !important;
}

#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}

a,
a:link,
a:visited,
#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #E9E2D0;
  text-decoration: none;
  border-bottom: none !important;
}

a:hover,
a:focus,
#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #F7CD92;
  text-decoration: underline;
}

#outer abbr,
#outer abbr[title],
#outer acronym {
  border: none !important;
  text-decoration: none !important;
  cursor: inherit !important;
}

#outer #main .userstuff a,
#outer #main .userstuff a:visited {
  color: #F2B96B !important;
  text-decoration: underline !important;
  text-decoration-color: rgba(242, 185, 107, 0.45) !important;
  text-underline-offset: 0.15em !important;
}

#outer #main .userstuff a:hover {
  color: #F7CD92 !important;
  text-decoration-color: #F7CD92 !important;
}

#outer #main .blurb .datetime,
#outer #main .datetime,
#outer #main li.comment .posted,
#outer #main .count,
#outer #main span.count,
#outer #main p.character_counter,
#outer #main .filters .count {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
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
  border: none !important;
  box-shadow: none !important;
  text-shadow: none !important;
}

#header,
#header.region {
  display: flex !important;
  flex-direction: column !important;
  align-items: center !important;
  box-sizing: border-box !important;
  padding: 3em 1.5em 0.8em !important;
  margin: 0 0 1em !important;
  text-align: center !important;
}

#header > * {
  flex: 0 0 auto !important;
  max-width: 100% !important;
}

#header h1.heading {
  order: 1 !important;
}

#header nav[aria-label],
#header > nav:not(#greeting) {
  order: 2 !important;
}

#header #greeting,
#header #login {
  order: 3 !important;
}

#header .clear,
#header h2.collections,
#header #admin-header,
#header .admin {
  order: 4 !important;
}

#header:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  visibility: hidden !important;
}

#header a,
#header a:link,
#header a:visited {
  color: #E9E2D0 !important;
  border: none !important;
}

#header .logo,
#header img.logo,
#header .heading sup {
  display: none !important;
}

#header .heading,
#header h1.heading {
  float: none !important;
  display: block !important;
  width: auto !important;
  margin: 0 auto !important;
  padding: 0 !important;
  text-align: center !important;
}

#header .heading a,
#header .heading a:link,
#header .heading a:visited {
  display: inline-block !important;
  background: none !important;
  color: rgba(233, 226, 208, 0.8) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.5em !important;
  font-weight: normal !important;
  letter-spacing: 0.3em !important;
  text-indent: 0.3em !important;
  text-transform: lowercase !important;
  padding: 0 !important;
  text-shadow: 0 0 22px rgba(242, 185, 107, 0.3) !important;
}

#header .heading a:hover {
  color: #F2B96B !important;
  text-decoration: none !important;
}

#header nav,
#header nav[aria-label] {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
}

#header .primary,
#header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  column-gap: 0.2em !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 1.6em auto 0 !important;
  padding: 0 !important;
  border-radius: 0 !important;
  text-align: center !important;
}

#header .primary > li,
#header ul.primary > li,
#header .user > li,
#header ul.user > li,
#header li.search,
#header .primary .search {
  display: block !important;
  float: none !important;
  clear: none !important;
  position: relative !important;
  margin: 0 !important;
  padding: 0 !important;
}

#header .primary > li:first-of-type {
  margin-left: 0 !important;
}

#header .primary a,
#header ul.primary > li > a,
#header .user a,
#header ul.user > li > a,
#header #greeting a {
  display: inline-block !important;
  padding: 0.5em 1.05em !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.09em !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  border-radius: 999px !important;
  white-space: nowrap !important;
}

#header .primary a:hover,
#header .primary a:focus,
#header ul.primary > li > a:hover,
#header .primary .dropdown:hover > a,
#header .primary .open > a,
#header #greeting a:hover,
#header #greeting a:focus,
#header #greeting .dropdown:hover > a,
#header ul.user > li > a:hover {
  background: rgba(242, 185, 107, 0.1) !important;
  color: #F2B96B !important;
  text-decoration: none !important;
}

#header li.search {
  margin-left: 0.9em !important;
}

#header .search form,
#header .search fieldset,
#header .search p,
#header #search > * {
  display: inline-block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  position: relative !important;
  vertical-align: middle !important;
}

#header .search input,
#header #site_search,
#header #search .text {
  box-sizing: border-box !important;
  width: 12em !important;
  height: auto !important;
  border: 1px solid transparent !important;
  border-radius: 999px !important;
  background: rgba(233, 226, 208, 0.07) !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  padding: 0.5em 1.1em !important;
  margin: 0 !important;
  outline: none !important;
  vertical-align: middle !important;
}

#header .search input:focus,
#header #site_search:focus {
  border-color: rgba(242, 185, 107, 0.5) !important;
  box-shadow: 0 0 0 3px rgba(242, 185, 107, 0.16) !important;
  color: #E9E2D0 !important;
  outline: none !important;
}

#header .search .submit,
#header .search span.submit.actions {
  display: inline-block !important;
  float: none !important;
  padding: 0 !important;
  margin: 0 0 0 0.3em !important;
}

#header .search input[type="submit"],
#header #search .button {
  width: auto !important;
  background: transparent !important;
  border: 1px solid rgba(242, 185, 107, 0.3) !important;
  color: #F2B96B !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.78em !important;
  padding: 0.45em 1em !important;
  cursor: pointer !important;
}

#header .search input[type="submit"]:hover,
#header #search .button:hover {
  background: #F2B96B !important;
  color: #23272F !important;
  border-color: #F2B96B !important;
}

#header .search [role="tooltip"],
#header .search .tip {
  background: #2A2F3A !important;
  color: rgba(233, 226, 208, 0.7) !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 10px !important;
  padding: 0.5em 0.9em !important;
  font-size: 0.75em !important;
  text-align: left !important;
  top: 2.8em !important;
  z-index: 60 !important;
}

#login,
#greeting,
#header #greeting {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  column-gap: 0.5em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.4em auto 0 !important;
  padding: 0 !important;
  opacity: 0.6;
}

#login:hover,
#greeting:hover,
#header #greeting:hover,
#header #greeting:focus-within {
  opacity: 1;
}

#header .user,
#header ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: center !important;
  z-index: 20 !important;
}

#header .user a,
#header ul.user > li > a,
#header #greeting a {
  font-size: 0.74em !important;
  padding: 0.4em 0.85em !important;
}

#greeting p.icon,
#header #greeting p.icon {
  float: none !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  order: -1 !important;
}

#greeting p.icon a {
  display: block !important;
  padding: 0 !important;
  border-radius: 50% !important;
  background: none !important;
}

#greeting img.icon,
#header #greeting .icon img {
  display: block !important;
  width: 22px !important;
  height: 22px !important;
  border-radius: 50% !important;
  border: 1px solid rgba(233, 226, 208, 0.2) !important;
  background: #2A2F3A !important;
}

#login p.user.actions {
  float: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#header .menu,
#header ul.menu,
#header .primary .menu,
#header .dropdown .menu,
#header #user_nav .menu,
#header #greeting .menu,
#small_login,
#header #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  box-sizing: border-box !important;
  width: 17em !important;
  margin: 0 !important;
  padding: 0.4em 0 !important;
  background: #2A2F3A !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
  overflow: hidden !important;
  text-align: left !important;
  z-index: 55 !important;
}

#header #greeting .menu {
  left: 0 !important;
  right: auto !important;
}

#header .menu li,
#header ul.menu li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.07) !important;
  text-align: left !important;
}

#header .menu li:last-child,
#header ul.menu li:last-child {
  border-bottom: none !important;
}

#header .menu a,
#header ul.menu a,
#header .dropdown .menu a,
#header .primary .menu a,
#header #greeting .dropdown .menu a {
  display: block !important;
  padding: 0.6em 1.2em !important;
  margin: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.78em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  white-space: normal !important;
  line-height: 1.4 !important;
}

#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus,
#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus {
  background: #F2B96B !important;
  color: #23272F !important;
  text-decoration: none !important;
}

#small_login {
  width: 20em !important;
  padding: 1em 1.2em !important;
  color: #E9E2D0 !important;
  overflow: visible !important;
}

#small_login dl,
#small_login dt,
#small_login dd,
#small_login .footnote,
#small_login .actions {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: left !important;
}

#small_login dt {
  padding: 0.6em 0 0.2em !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.75em !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
}

#small_login input[type="text"],
#small_login input[type="password"] {
  box-sizing: border-box !important;
  width: 100% !important;
  background: rgba(233, 226, 208, 0.07) !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  color: #E9E2D0 !important;
  padding: 0.45em 0.9em !important;
}

#small_login input[type="submit"],
#small_login .action {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(242, 185, 107, 0.3) !important;
  border-radius: 999px !important;
  color: #F2B96B !important;
  text-transform: lowercase !important;
  font-size: 0.78em !important;
  padding: 0.45em 1.1em !important;
  margin: 0.6em 0 0 !important;
  cursor: pointer !important;
}

#small_login input[type="submit"]:hover {
  background: #F2B96B !important;
  color: #23272F !important;
}

#small_login .footnote li {
  display: inline-block !important;
  float: none !important;
  padding: 0 0.6em 0 0 !important;
}

#small_login .footnote a {
  color: rgba(233, 226, 208, 0.6) !important;
  font-size: 0.75em !important;
  padding: 0 !important;
}

#outer #header h2.collections,
#header h2.collections {
  display: block !important;
  background: rgba(242, 185, 107, 0.12) !important;
  background-image: none !important;
  color: #F7CD92 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.3em !important;
  font-weight: normal !important;
  border-radius: 14px !important;
  margin: 1.2em auto 0 !important;
  padding: 0.7em 1.4em !important;
  max-width: 40em !important;
}

#header .donate,
#header .banner,
#outer #admin-banner,
#outer .admin-banner,
#outer .banner {
  background: rgba(242, 185, 107, 0.07) !important;
  background-image: none !important;
  border: 1px solid rgba(242, 185, 107, 0.2) !important;
  border-radius: 14px !important;
  color: #E9E2D0 !important;
  box-shadow: none !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main ul.news,
#outer #main .social,
#outer #main .follow,
#outer #main p.muted.notice,
#outer p.muted.notice,
#outer #main .notice.muted {
  display: none !important;
}

#dashboard,
#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.5em 0 !important;
  margin-top: 0.4em !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#dashboard .heading,
#dashboard h4.heading,
#dashboard h3.heading,
#dashboard h4.landmark.heading,
#outer #dashboard .landmark {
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
  opacity: 0 !important;
}

#dashboard ul,
#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.navigation.actions {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  column-width: 10em !important;
  column-gap: 1.4em !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
  text-align: right !important;
}

#outer #dashboard > ul:first-of-type,
#outer #dashboard > ul.navigation:first-of-type,
#outer #dashboard > ul.navigation.actions:first-of-type {
  border-top: none !important;
  padding-top: 0.3em !important;
}

#dashboard li,
#outer #dashboard ul li {
  display: block !important;
  float: none !important;
  position: relative !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  page-break-inside: avoid !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul {
  column-width: auto !important;
  column-count: 1 !important;
}

#dashboard a,
#dashboard span,
#outer #dashboard ul li a,
#outer #dashboard ul li span {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0.45em 0.9em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 999px 0 0 999px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: rgba(233, 226, 208, 0.72) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.12em !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
  white-space: normal !important;
  text-align: right !important;
}

#dashboard a:hover,
#dashboard a:focus,
#outer #dashboard ul li a:hover {
  color: #F7CD92 !important;
  background: rgba(242, 185, 107, 0.1) !important;
  text-decoration: none !important;
}

#dashboard .current,
#dashboard span.current,
#outer #dashboard ul li span.current {
  background: rgba(242, 185, 107, 0.14) !important;
  color: #F7CD92 !important;
}

#dashboard .current a,
#dashboard span.current a {
  background: transparent !important;
  color: #F7CD92 !important;
  padding: 0 !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul {
  position: absolute !important;
  left: 0 !important;
  right: auto !important;
  top: 100% !important;
  z-index: 54 !important;
  box-sizing: border-box !important;
  min-width: 100% !important;
  margin: 0.2em 0 0 !important;
  padding: 0.4em 0 !important;
  background: #2A2F3A !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
  overflow: hidden !important;
}

#outer #dashboard .secondary a,
#outer #dashboard .secondary span {
  border-radius: 0 !important;
}

#outer #dashboard .secondary:not(.hidden):not([style*="display"]) {
  display: block !important;
}

#main {
  max-width: 62em;
  margin: 0 auto;
  padding: 1.5em 2.5em 7em;
}

#main,
#outer #main,
#outer #main.region {
  display: flow-root !important;
  box-sizing: border-box !important;
  position: relative !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#main.dashboard {
  max-width: none;
}

#main.filtered,
#main.inbox-show,
#main.bookmarks-index,
#main.works-index,
#main.series-index,
#main.collections-index,
#main.users-show,
#main.readings-index,
#main.stats-index,
#main.subscriptions-index {
  max-width: 78em;
}

#main.home {
  padding-top: 2em;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main .navigation.actions,
#outer #main ul.navigation.actions,
#outer #main .navigation.actions.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  column-gap: 0.35em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  height: auto !important;
  margin: 0.6em 0 0.25em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main .navigation.actions.module {
  display: block !important;
  margin: -0.6em 0 1.6em !important;
}

#outer #main .navigation.actions.module > ul.actions,
#outer #main > h2.heading + ul.navigation.actions,
#outer #main > h2.heading + ul.actions,
#outer #main .user.home .primary.header ul.actions {
  justify-content: center !important;
  margin: 0 !important;
}

#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main ul.actions li,
#outer #main .navigation.actions li {
  float: none !important;
  position: relative !important;
  margin: 0 0 0.35em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  vertical-align: middle !important;
  line-height: 1.4 !important;
}

#outer #main p.actions,
#outer #main dd.actions,
#outer #main span.actions,
#outer #main li.actions {
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main p.submit,
#outer #main p.submit.actions,
#outer #main dd.submit.actions,
#outer #main .submit.actions {
  text-align: right !important;
}

#outer #main .heading .actions,
#outer #main .heading ul.actions,
#outer #main .heading .action,
#outer #main .heading span.actions,
#outer #main .heading p.actions {
  display: inline-flex !important;
  vertical-align: middle !important;
  margin: 0 0 0 0.6em !important;
  padding: 0 !important;
  font-size: 0.6em !important;
}

#outer #main ul.actions li form,
#outer #main .actions li form,
#outer #main .actions form.button_to,
#outer #main li.comment .actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  max-width: none !important;
  clear: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
#outer #main .actions button,
#outer #main .actions label,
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
#outer #main .narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(242, 185, 107, 0.3) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #F2B96B !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.74em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  padding: 0.55em 1.25em !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  cursor: pointer !important;
  vertical-align: middle !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:hover,
#outer #main .actions button:hover,
#outer #main .actions label:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: #F2B96B !important;
  color: #23272F !important;
  border-color: #F2B96B !important;
  text-decoration: none !important;
}

#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .navigation .current,
#outer #main .navigation li.current a,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main .current,
#outer #main a.current,
#outer #main .html.form a.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  background: #F2B96B !important;
  background-image: none !important;
  color: #23272F !important;
  border: 1px solid #F2B96B !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.74em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  padding: 0.55em 1.25em !important;
  white-space: nowrap !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #23272F !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main .actions .disabled,
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover,
#outer #main .actions .disabled:hover {
  cursor: default !important;
  background: transparent !important;
  border-color: rgba(233, 226, 208, 0.12) !important;
  color: rgba(233, 226, 208, 0.35) !important;
  opacity: 1 !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  border-color: #F2B96B !important;
  color: #F7CD92 !important;
  text-shadow: 0 0 12px rgba(242, 185, 107, 0.5) !important;
}

#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #F2B96B !important;
  color: #23272F !important;
}

#outer #main .delete a,
#outer #main span.delete,
#outer #main span.delete a {
  box-shadow: none !important;
  border: none !important;
}

#outer #main .actions .unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.defaulted,
#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: rgba(233, 226, 208, 0.45) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  padding: 0.55em 1.1em !important;
  vertical-align: middle !important;
  margin: 0 !important;
}

#outer #main .actions .replied,
#outer #main span.replied,
#outer #main li.comment .replied {
  color: #F7CD92 !important;
  border-color: rgba(242, 185, 107, 0.6) !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 0.4em 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: center !important;
}

#outer #main #leave_filters,
#outer #main a#leave_filters {
  display: block !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main nav.pagination,
#outer #main ol.pagination.actions,
#outer #main .pagination ol,
#outer #main .pagy-nav ol {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  column-gap: 0.35em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.4em auto !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: center !important;
  list-style: none !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li,
#outer #main .pagination .gap {
  display: block !important;
  float: none !important;
  margin: 0 0 0.35em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .pagination .gap,
#outer #main .pagination li.gap,
#outer #main .pagination span.gap {
  color: rgba(233, 226, 208, 0.35) !important;
  font-size: 0.8em !important;
  padding: 0 0.2em !important;
}

#outer #main .pagination .disabled,
#outer #main .pagination span.disabled,
#outer #main .pagination li.previous > span,
#outer #main .pagination li.next > span {
  display: inline-block !important;
  border: 1px solid rgba(233, 226, 208, 0.1) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.3) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.74em !important;
  padding: 0.55em 1.25em !important;
}

#outer #main .expandable.secondary,
#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main .dropdown .menu,
#outer #main ul.menu,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .work.navigation .secondary,
#outer #main .work.navigation .download .secondary {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  z-index: 54 !important;
  box-sizing: border-box !important;
  flex-direction: column !important;
  align-items: stretch !important;
  justify-content: flex-start !important;
  column-gap: 0 !important;
  width: auto !important;
  min-width: 15em !important;
  max-width: 30em !important;
  height: auto !important;
  margin: 0.4em 0 0 !important;
  padding: 0.4em 0 !important;
  background: #2A2F3A !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
  overflow: visible !important;
  text-align: left !important;
  color: #E9E2D0 !important;
}

#outer #main .expandable.secondary.hidden,
#outer #main ul.expandable.secondary.hidden,
#outer #main #chapter_index.hidden,
#outer #main .navigation.actions .secondary.hidden,
#outer #main ul.actions .secondary.hidden,
#outer #main .actions ul.expandable.hidden,
#outer #main .actions div.expandable.hidden,
#outer #main .dropdown .menu.hidden,
#outer #main ul.menu.hidden,
#outer #main li.download ul.hidden,
#outer #main li.chapter ul.hidden,
#outer #main li.share .expandable.hidden,
#outer #main .work.navigation .secondary.hidden {
  display: none !important;
}

#outer #main .expandable.secondary:not(.hidden):not([style*="display"]),
#outer #main ul.expandable.secondary:not(.hidden):not([style*="display"]),
#outer #main #chapter_index:not(.hidden):not([style*="display"]),
#outer #main .navigation.actions .secondary:not(.hidden):not([style*="display"]),
#outer #main ul.actions .secondary:not(.hidden):not([style*="display"]),
#outer #main .actions ul.expandable:not(.hidden):not([style*="display"]),
#outer #main .actions div.expandable:not(.hidden):not([style*="display"]),
#outer #main .dropdown .menu:not(.hidden):not([style*="display"]),
#outer #main ul.menu:not(.hidden):not([style*="display"]),
#outer #main li.download ul:not(.hidden):not([style*="display"]),
#outer #main li.chapter ul:not(.hidden):not([style*="display"]),
#outer #main li.share .expandable:not(.hidden):not([style*="display"]),
#outer #main .work.navigation .secondary:not(.hidden):not([style*="display"]) {
  display: block !important;
}

#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  display: block !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main li.chapter .expandable.secondary,
#outer #main #chapter_index {
  min-width: 22em !important;
}

#outer #main .expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .secondary li,
#outer #main .dropdown .menu > li,
#outer #main ul.menu > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li {
  display: block !important;
  float: none !important;
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.07) !important;
  text-align: left !important;
}

#outer #main .expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main .dropdown .menu > li:last-child,
#outer #main ul.menu > li:last-child,
#outer #main li.download ul > li:last-child {
  border-bottom: none !important;
}

#outer #main .expandable.secondary li a,
#outer #main .expandable.secondary li .action,
#outer #main #chapter_index li a,
#outer #main .navigation.actions .secondary a,
#outer #main ul.actions .secondary a,
#outer #main .actions .expandable a,
#outer #main .dropdown .menu a,
#outer #main ul.menu a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0.65em 1.2em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  text-align: left !important;
  text-decoration: none !important;
  white-space: normal !important;
}

#outer #main .expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover,
#outer #main .navigation.actions .secondary a:hover,
#outer #main .actions .expandable a:hover,
#outer #main .dropdown .menu a:hover,
#outer #main ul.menu a:hover,
#outer #main li.download ul li a:hover {
  background: rgba(242, 185, 107, 0.14) !important;
  color: #F2EBD9 !important;
  text-decoration: none !important;
}

#outer #main .expandable.secondary form,
#outer #main #chapter_index form,
#outer #main .actions .expandable form,
#outer #main .expandable.secondary fieldset,
#outer #main #chapter_index fieldset,
#outer #main .expandable.secondary form dl,
#outer #main #chapter_index form dl {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .expandable.secondary form p,
#outer #main #chapter_index form p,
#outer #main .actions .expandable form p {
  display: flex !important;
  align-items: center !important;
  column-gap: 0.5em !important;
  margin: 0 !important;
  padding: 0.7em 1em !important;
  clear: none !important;
}

#outer #main .expandable.secondary form label,
#outer #main #chapter_index form label,
#outer #main .actions .expandable label.landmark {
  display: none !important;
}

#outer #main .expandable.secondary select,
#outer #main #chapter_index select,
#outer #main .actions .expandable select {
  flex: 1 1 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  font-size: 0.85em !important;
}

#outer #main .expandable.secondary .submit,
#outer #main #chapter_index .submit,
#outer #main .navigation.actions .secondary .submit,
#outer #main .navigation.actions .secondary span.actions,
#outer #main #chapter_index span.actions {
  display: block !important;
  float: none !important;
  flex: 0 0 auto !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"],
#outer #main .actions .expandable input[type="submit"] {
  display: inline-block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0.5em 1em !important;
}

#outer #main .work.navigation .secondary p {
  padding: 0.7em 1em !important;
}

#outer #main form,
#outer #main fieldset,
#outer #main form dl,
#outer #main fieldset fieldset,
#outer #main fieldset dl dl,
#outer #main fieldset fieldset fieldset,
#outer #main fieldset fieldset dl dl,
#outer #main form dl dt,
#outer #main form dl dd,
#outer #main dd.hideme,
#outer #main .toggled form,
#outer #main .dynamic form,
#outer #main form blockquote.userstuff,
fieldset,
form dl,
fieldset fieldset,
fieldset dl dl,
.toggled form,
.dynamic form {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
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
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main form.filters,
#outer #main form.inbox,
#outer #main .dynamic form,
#outer #main form.new_comment,
#outer #main li.blurb form,
#outer #main .listbox form,
#outer #main .actions form,
#outer #main .expandable.secondary form,
#outer #main #chapter_index form {
  max-width: 100% !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset,
#outer #main > form > fieldset,
#outer #main > .wrapper > form > fieldset {
  margin: 0 0 2.2em !important;
  padding: 1.2em 0 0 !important;
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset,
#outer #main > form fieldset fieldset,
#outer #main dd fieldset {
  margin: 0.5em 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  display: block !important;
  float: none !important;
  height: auto !important;
  width: auto !important;
  opacity: 1 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  margin: 0 0 0.6em 0 !important;
  color: #F2EBD9 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 1.35em !important;
  line-height: 1.3 !important;
  text-transform: none !important;
  letter-spacing: normal !important;
}

#outer #main dd fieldset legend,
#outer #main fieldset fieldset legend,
#outer #main .post.comment legend,
#outer #main form.new_comment legend,
#outer #main .filters legend,
#outer #main .listbox legend,
#outer #main #inbox-filters legend,
#outer #main form.inbox fieldset.comments legend,
#outer #main .expandable.secondary legend,
#outer #main #chapter_index legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  display: inline-block !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
  font-size: 0.5em !important;
}

#outer #main fieldset .heading.landmark + dl,
#outer #main fieldset > dl {
  margin-top: 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl:not(.stats):not(.meta):not(.index):not(.statistics) {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 1.4em !important;
  align-items: start !important;
  margin: 0.4em 0 !important;
  padding: 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl:not(.stats):not(.meta):not(.index):not(.statistics) > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 14em !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.75em 0 0.3em !important;
  border: none !important;
  border-bottom: none !important;
  overflow-wrap: normal !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl:not(.stats):not(.meta):not(.index):not(.statistics) > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.3em 0 0.5em !important;
  border: none !important;
}

#outer #main form dl dt,
#outer #main form dl dd,
#outer #main fieldset dl dt,
#outer #main fieldset dl dd,
#outer #main form dd + dd {
  border-color: rgba(233, 226, 208, 0.1) !important;
  margin-left: 0 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label,
#outer #main .filters dl.range dt label {
  color: rgba(233, 226, 208, 0.55) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  line-height: 1.5 !important;
  text-transform: lowercase !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span,
#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #E9E2D0 !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required {
  color: rgba(242, 185, 107, 0.85) !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete,
#outer #main .post .required .warnings {
  color: #E9E2D0 !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 1.4em !important;
  padding: 0.4em 1em !important;
  background: rgba(242, 185, 107, 0.08) !important;
  border: none !important;
  border-radius: 999px !important;
  color: rgba(242, 185, 107, 0.85) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.08em !important;
  text-transform: lowercase !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main .character_counter .value,
#outer #main form dd p.informational,
#outer #main p.footnote,
#outer #main .footnote {
  float: none !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  padding: 0 !important;
  margin: 0.4em 0 0.6em !important;
  text-transform: none !important;
}

#outer #main p.character_counter {
  margin: 0.35em 0 0.7em !important;
  font-size: 0.72em !important;
  text-align: right !important;
}

#outer #main .footnote a,
#outer #main .footnote a.help {
  color: rgba(242, 185, 107, 0.8) !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li,
#outer #main form dd ul.dependent li {
  display: block !important;
  margin: 0.35em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main form p {
  clear: right !important;
  margin: 0 !important;
  padding: 0.4em 0 !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main fieldset.submit,
#outer #main form.post p.submit.actions,
#outer #main form.verbose p.submit.actions {
  margin: 0.6em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: right !important;
}

#outer #main fieldset.submit legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main fieldset.submit,
#outer #main > form > fieldset.submit {
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
  padding-top: 1.4em !important;
}

#outer #main p.submit.actions input + input,
#outer #main p.submit.actions input + a,
#outer #main p.submit.actions a + input {
  margin-left: 0.4em !important;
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
#outer #main input.text,
#outer #main textarea,
#outer #main select,
#outer #main .navigation select,
#outer #main .actions select,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  box-sizing: border-box !important;
  max-width: 100% !important;
  height: auto !important;
  background: rgba(233, 226, 208, 0.07) !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  padding: 0.5em 0.9em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.5 !important;
}

#outer #main textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main textarea.mce-editor {
  border-radius: 14px !important;
  padding: 0.8em 1em !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 1em !important;
  line-height: 1.7 !important;
  min-height: 9em !important;
  resize: vertical !important;
}

#outer #main select {
  padding-right: 2em !important;
  cursor: pointer !important;
}

#outer #main select[multiple],
#outer #main select[size] {
  border-radius: 14px !important;
  padding: 0.5em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #2A2F3A !important;
  color: #E9E2D0 !important;
}

#outer #main input.number,
#outer #main input[type="number"] {
  width: 5em !important;
}

input:focus,
textarea:focus,
select:focus,
#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  background: rgba(233, 226, 208, 0.07) !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border-color: #F2B96B !important;
  box-shadow: 0 0 0 3px rgba(242, 185, 107, 0.2) !important;
  outline: none !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 17px !important;
  height: 17px !important;
  min-width: 17px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 1.5px solid rgba(242, 185, 107, 0.8) !important;
  border-radius: 5px !important;
  background: rgba(233, 226, 208, 0.07) !important;
  box-shadow: none !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  color: #E9E2D0 !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #F2B96B !important;
  border-color: #F2B96B !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 1px !important;
  left: 5px !important;
  width: 4px !important;
  height: 9px !important;
  border: solid #23272F !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
  display: block !important;
}

#outer #main input[type="radio"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 4px !important;
  left: 4px !important;
  width: 6px !important;
  height: 6px !important;
  border-radius: 50% !important;
  background: #23272F !important;
  display: block !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  box-shadow: 0 0 0 3px rgba(242, 185, 107, 0.2) !important;
}

#outer #main input[type="radio"] + label,
#outer #main input[type="checkbox"] + label {
  padding-left: 0 !important;
}

#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(233, 226, 208, 0.07) !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  padding: 0.4em 0.5em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.85em !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid rgba(242, 185, 107, 0.3) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #F2B96B !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.85em !important;
  padding: 0.45em 1.1em !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: #F2B96B !important;
  color: #23272F !important;
}

#outer #main ul.autocomplete {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag {
  display: inline-block !important;
  float: none !important;
  margin: 0 0.4em 0.45em 0 !important;
  padding: 0.3em 0.9em !important;
  background: rgba(242, 185, 107, 0.1) !important;
  border: 1px solid rgba(242, 185, 107, 0.25) !important;
  border-radius: 999px !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  margin: 0 0 0 0.5em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: rgba(242, 185, 107, 0.9) !important;
  font-weight: normal !important;
  text-decoration: none !important;
}

#outer #main .autocomplete li.added .delete a:hover {
  color: #E8987E !important;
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
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #2A2F3A !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
  overflow: hidden !important;
  color: #E9E2D0 !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #E9E2D0 !important;
  margin: 0 !important;
  padding: 0.3em 0 !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
div.autocomplete.dropdown ul li,
div.autocomplete.dropdown ul li.odd,
div.autocomplete.dropdown ul li.even,
#outer #main .autocomplete .dropdown ul li,
#outer #main div.autocomplete.dropdown ul li {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  margin: 0 !important;
  padding: 0.5em 1em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.9em !important;
  cursor: pointer !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
div.autocomplete.dropdown ul li:hover,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected,
#outer #main div.autocomplete.dropdown ul li:hover,
#outer #main div.autocomplete.dropdown ul li.selected {
  background: #F2B96B !important;
  background-image: none !important;
  color: #23272F !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
div.autocomplete.dropdown .notice,
div.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.5em 1em !important;
  color: rgba(233, 226, 208, 0.6) !important;
  font-size: 0.85em !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #E8987E !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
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
  margin: 0.5em 0 0 !important;
  padding: 0.5em 1em !important;
  background: rgba(232, 152, 126, 0.1) !important;
  border: none !important;
  border-left: 3px solid #E8987E !important;
  border-radius: 0 12px 12px 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #E8987E !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after,
#outer #main .LV_validation_message:before,
#outer #main .LV_validation_message:after {
  content: none !important;
  display: none !important;
  border: none !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error {
  color: #E8987E !important;
  background: transparent !important;
}

#outer #main .html.form p.actions,
#outer #main .rtf.form p.actions,
#outer #main #content-html-form p.actions,
#outer #main #content-rtf-form p.actions {
  display: flex !important;
  column-gap: 0.35em !important;
  justify-content: flex-end !important;
  margin: 0 0 0.5em !important;
}

#outer #main .tox-tinymce {
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: none !important;
  overflow: hidden !important;
}

#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area,
#outer #main .tox:not([dir="rtl"]) {
  background: #2A2F3A !important;
  background-image: none !important;
  border-color: rgba(233, 226, 208, 0.08) !important;
  box-shadow: none !important;
}

#outer #main .tox .tox-toolbar__group {
  border-color: rgba(233, 226, 208, 0.08) !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 8px !important;
  box-shadow: none !important;
  color: #E9E2D0 !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #E9E2D0 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: rgba(242, 185, 107, 0.14) !important;
  color: #E9E2D0 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #F2B96B !important;
  color: #23272F !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #23272F !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: rgba(233, 226, 208, 0.3) !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: rgba(233, 226, 208, 0.5) !important;
}

#outer #main ol.index,
#outer #main ul.index,
#outer #main dl.index {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main ol.index,
#outer #main ul.index {
  position: relative !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.filtered .index + h4.landmark,
#outer #main.filtered .index + .landmark,
#outer #main.filtered ol.index ~ .pagination,
#outer #main.filtered ol.index ~ nav.pagination,
#outer #main.filtered .index + div.pagination {
  clear: both !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even) {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  border-left: 2px solid rgba(214, 178, 122, 0.35) !important;
  padding: 0 0 4em 40px !important;
  margin: 0 0 0 9px !important;
  overflow: visible !important;
}

#outer #main li.blurb:last-child {
  padding-bottom: 1.5em !important;
}

#outer #main li.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: -10px !important;
  top: 30px !important;
  width: 18px !important;
  height: 18px !important;
  border-radius: 50% !important;
  background-image: radial-gradient(circle at 38% 32%, #FFE9BD 0, #F2B96B 55%, #C98A3F 100%) !important;
  box-shadow: 0 0 16px 4px rgba(242, 185, 107, 0.35),
    0 0 44px 12px rgba(242, 185, 107, 0.12) !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  position: absolute !important;
  left: -5px !important;
  top: 22px !important;
  width: 8px !important;
  height: 8px !important;
  border-radius: 2px !important;
  background: #3A4150 !important;
}

#outer #main li.blurb:hover:before {
  box-shadow: 0 0 20px 6px rgba(242, 185, 107, 0.5),
    0 0 60px 18px rgba(242, 185, 107, 0.18) !important;
}

#outer #main li.blurb.draft:before,
#outer #main li.blurb.unread:before,
#outer #main li.blurb.mystery:before {
  background-image: radial-gradient(circle at 38% 32%, rgba(233, 226, 208, 0.9) 0, rgba(233, 226, 208, 0.45) 55%, rgba(233, 226, 208, 0.2) 100%) !important;
  box-shadow: 0 0 12px 3px rgba(233, 226, 208, 0.12) !important;
}

#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > .landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main .blurb .header,
#outer #main .blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  position: static !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  min-height: 0 !important;
}

#outer #main .blurb .header .heading,
#outer #main .blurb h4.heading,
#outer #main .blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main .blurb .datetime,
#outer #main li.blurb .header .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  order: -2 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  text-align: left !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 10.5px !important;
  line-height: 1.4 !important;
}

#outer #main .blurb h4.heading {
  font-size: 0 !important;
  line-height: 1.2 !important;
  margin: 0 !important;
  text-align: left !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h4.heading a:first-of-type:link,
#outer #main .blurb h4.heading a:first-of-type:visited {
  display: block !important;
  margin: 0 0 0.25em 0 !important;
  padding: 0 !important;
  max-width: 92% !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 27px !important;
  line-height: 1.28 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #F2EBD9 !important;
  border: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #F2B96B !important;
  text-decoration: none !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a[rel="author"]:link,
#outer #main .blurb h4.heading a[rel="author"]:visited,
#outer #main .blurb h4.heading a[href*="/users/"],
#outer #main .blurb h4.heading a[href*="/collections/"] {
  display: inline-block !important;
  margin: 0.15em 0 0 !important;
  max-width: none !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 13.5px !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  color: rgba(233, 226, 208, 0.6) !important;
  border: none !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  color: #F7CD92 !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
  font-size: 13.5px !important;
  font-style: italic !important;
  color: rgba(233, 226, 208, 0.4) !important;
}

#outer #main .blurb h4.heading img {
  display: inline-block !important;
  width: 13px !important;
  height: 13px !important;
  margin: 0 0 0 0.4em !important;
  vertical-align: baseline !important;
  opacity: 0.7 !important;
}

#outer #main .blurb h4.heading .status,
#outer #main .blurb h4.heading span.status {
  display: inline-block !important;
  margin: 0 0.4em 0.3em 0 !important;
  padding: 0.25em 0.8em !important;
  background: rgba(233, 226, 208, 0.06) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0.08em !important;
  text-transform: lowercase !important;
}

#outer #main .blurb h5.fandoms {
  text-align: left !important;
  margin: 0.45em 0 0 !important;
  padding: 0 !important;
  font-weight: normal !important;
  font-size: 1em !important;
  border: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.76em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(242, 185, 107, 0.8) !important;
  border: none !important;
  background: none !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #F2B96B !important;
  text-decoration: underline !important;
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
  box-shadow: none !important;
}

#outer #main .blurb ul.required-tags {
  display: block !important;
  order: -1 !important;
  margin: 0 0 0.9em 0 !important;
  padding: 0 !important;
  list-style: none !important;
  text-align: left !important;
  line-height: 1.8 !important;
  white-space: normal !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 0.9em 0 0 !important;
  padding: 0 !important;
  line-height: 1.6 !important;
  vertical-align: middle !important;
}

#outer #main .blurb ul.required-tags li a {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
  background: none !important;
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

#outer #main .blurb .required-tags span[class*="rating-"],
#outer #main .blurb .required-tags span[class*="category-"],
#outer #main .blurb .required-tags span[class*="warning-"],
#outer #main .blurb .required-tags span[class*="complete-"] {
  display: inline !important;
  font-size: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer #main .blurb .required-tags span[class*="rating-"]:after,
#outer #main .blurb .required-tags span[class*="category-"]:after,
#outer #main .blurb .required-tags span[class*="warning-"]:after,
#outer #main .blurb .required-tags span[class*="complete-"]:after {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 11px !important;
  font-weight: normal !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  white-space: nowrap !important;
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .blurb .required-tags .rating-general-audience:after {
  content: "general" !important;
}

#outer #main .blurb .required-tags .rating-teen:after {
  content: "teen" !important;
}

#outer #main .blurb .required-tags .rating-mature:after {
  content: "mature" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  content: "explicit" !important;
}

#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after {
  content: "not rated" !important;
}

#outer #main .blurb .required-tags .category-gen:after {
  content: "gen" !important;
}

#outer #main .blurb .required-tags .category-het:after {
  content: "f/m" !important;
}

#outer #main .blurb .required-tags .category-slash:after {
  content: "m/m" !important;
}

#outer #main .blurb .required-tags .category-femslash:after {
  content: "f/f" !important;
}

#outer #main .blurb .required-tags .category-multi:after {
  content: "multi" !important;
}

#outer #main .blurb .required-tags .category-other:after {
  content: "other" !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  content: "warnings" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "chose not to warn" !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  content: "finished" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "unfinished" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .warning-yes:after {
  color: #E8987E !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  color: rgba(242, 185, 107, 0.85) !important;
}

#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .external-work,
#outer #main .blurb ul.required-tags li:has(.warning-no),
#outer #main .blurb ul.required-tags li:has(.category-none),
#outer #main .blurb ul.required-tags li:has(.external-work),
#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
  margin: 0 !important;
}

#outer #main .blurb ul.tags,
#outer #main li.blurb > ul.tags {
  margin: 1em 0 0 !important;
  padding: 0 !important;
  line-height: 2 !important;
  border: none !important;
  background: transparent !important;
  text-indent: 0 !important;
  overflow-wrap: anywhere !important;
}

#outer a.tag,
#outer a.tag:visited,
#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main dl.meta .tags a.tag,
#outer #main ul.tags a.tag,
#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.warnings a {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 12.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.01em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.5) !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a:hover {
  background: none !important;
  color: #F2B96B !important;
  text-decoration: none !important;
  outline: none !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li,
#outer #main ul.commas li {
  display: inline !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li strong,
#outer #main .blurb .tags li.warnings strong {
  font-weight: normal !important;
}

#outer #main .tags.commas li:after,
#outer #main ul.commas li:after {
  content: "" !important;
  margin: 0 !important;
}

#outer #main .blurb ul.tags li:not(:last-child):after,
#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: " · " !important;
  color: rgba(233, 226, 208, 0.2) !important;
  margin: 0 0.15em !important;
}

#outer #main .blurb .tags li.relationships a.tag,
#outer #main dl.meta dd.relationship a.tag {
  color: rgba(242, 185, 107, 0.9) !important;
}

#outer #main .blurb .tags li.warnings a.tag,
#outer #main dl.meta dd.warning a.tag,
#outer #main dl.meta dd.rating a.tag[href*="Explicit"] {
  color: #E8987E !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(233, 226, 208, 0.4) !important;
}

#outer #main li.blurb blockquote.userstuff,
#outer #main li.blurb .summary,
#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 1.1em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 16px !important;
  line-height: 1.95 !important;
  color: rgba(233, 226, 208, 0.85) !important;
  max-width: none !important;
  text-align: left !important;
}

#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 0 !important;
}

#outer #main li.blurb blockquote.userstuff p + p {
  margin-top: 0.6em !important;
}

#outer #main li.blurb ul.series,
#outer #main .blurb ul.series {
  margin: 1em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  border: none !important;
  background: transparent !important;
}

#outer #main li.blurb ul.series li {
  display: block !important;
  margin: 0 0 0.25em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.04em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main li.blurb ul.series li strong {
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main li.blurb ul.series li a {
  color: rgba(242, 185, 107, 0.85) !important;
  font-size: 13px !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main .blurb dl.stats,
#outer #main dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.2em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main dl.stats dt,
#outer #main dl.stats dd,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
  white-space: nowrap !important;
}

#outer #main dl.stats dt:before,
#outer #main dl.stats dd:before,
#outer #main dt.kudos:before,
#outer #main dd.kudos:before,
#outer #main dl.stats .kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.04em !important;
  font-size: 10.5px !important;
  line-height: 2 !important;
  color: rgba(233, 226, 208, 0.3) !important;
  margin: 0 0.35em 0 0 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.02em !important;
  font-size: 11.5px !important;
  line-height: 2 !important;
  margin: 0 1.3em 0 0 !important;
  color: rgba(233, 226, 208, 0.6) !important;
}

#outer #main .blurb dl.stats dd.kudos {
  color: rgba(242, 185, 107, 0.8) !important;
}

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd.kudos a,
#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd.kudos a {
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  text-decoration: none !important;
  border: none !important;
  color: rgba(242, 185, 107, 0.85) !important;
}

#outer #main .blurb dl.stats dd a:hover,
#outer #main dl.meta dl.stats dd a:hover {
  color: #F7CD92 !important;
  text-decoration: underline !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb ul.actions {
  margin: 1em 0 0 !important;
}

#outer #main li.blurb p.caution.notice,
#outer #main li.blurb p.notice {
  display: inline-block !important;
  margin: 0.8em 0 0 !important;
}

#outer #main p.status,
#outer #main .bookmark p.status,
#outer #main li.blurb p.status {
  position: static !important;
  float: none !important;
  display: block !important;
  order: -3 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.4em !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  line-height: 1.6 !important;
}

#outer #main p.status a,
#outer #main p.status > span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  position: static !important;
  float: none !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 10px 0 0 !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  font-size: 0 !important;
}

#outer #main p.status .text,
#outer #main p.status .count,
#outer #main p.status span.count,
#outer #main .bookmark p.status .text,
#outer #main .bookmark p.status .private ~ .text,
#outer #main .bookmark p.status .rec ~ .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  margin: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  font-size: 10px !important;
  color: rgba(233, 226, 208, 0.38) !important;
}

#outer #main p.status .count:after,
#outer #main p.status span.count:after {
  content: " bookmarks" !important;
  letter-spacing: 0.14em !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #F7CD92 !important;
  font-weight: normal !important;
  text-shadow: 0 0 12px rgba(242, 185, 107, 0.5) !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user,
#outer #main li.blurb > .user.module {
  background: rgba(233, 226, 208, 0.04) !important;
  border: none !important;
  border-radius: 14px !important;
  box-shadow: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 1em 1.3em !important;
  overflow-wrap: anywhere !important;
}

#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline {
  margin: 0 0 0.2em !important;
  padding: 0 !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 0.95em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.6) !important;
}

#outer #main .bookmark .user h5.byline a {
  color: rgba(242, 185, 107, 0.85) !important;
}

#outer #main li.blurb .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb div.user p.datetime {
  position: static !important;
  float: none !important;
  display: block !important;
  order: 0 !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
}

#outer #main .blurb h6.meta.heading,
#outer #main li.blurb .user.module h6.meta.heading {
  display: inline !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 10.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.35) !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags,
#outer #main .blurb h6.meta.heading + ul.meta {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none !important;
  line-height: 1.9 !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: "" !important;
  display: block !important;
  height: 0.4em !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  font-size: 12.5px !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: " · " !important;
  color: rgba(233, 226, 208, 0.2) !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  max-width: none !important;
  text-align: left !important;
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: rgba(233, 226, 208, 0.85) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 15px !important;
  line-height: 1.85 !important;
}

#outer #main .bookmark .user ul.actions,
#outer #main li.blurb .user.module ul.actions {
  margin: 0.9em 0 0 !important;
}

#outer #main li.blurb .new.dynamic,
#outer #main li.blurb .dynamic {
  clear: both !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module,
#outer #main li.skin.blurb .header,
#outer #main li.tagset.blurb .header {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding: 0 0 0 64px !important;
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
  border-radius: 12px !important;
  background: #2A2F3A !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 12px !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.user.blurb .header h4.heading a:first-of-type,
#outer #main li.collection.blurb .header h4.heading a:first-of-type {
  font-size: 22px !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  overflow: visible !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main li.user.short.blurb .header.module,
#outer #main.bookmarks-index li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: static !important;
  min-height: 0 !important;
  padding: 0 !important;
  max-width: 100% !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 0.3em !important;
}

#outer #main li.user.short.blurb .header.module h5.byline,
#outer #main li.user.short.blurb .header.module .byline {
  order: 2 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 1em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main li.user.short.blurb .header.module h5.byline a {
  color: rgba(242, 185, 107, 0.85) !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb p.datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime,
#outer #main ol.bookmark.index li.user.short.blurb .datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  top: auto !important;
  right: auto !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0.4em 0 0 !important;
  text-align: left !important;
  white-space: normal !important;
}

#outer #main .icon a,
#outer #main p.icon a,
#outer #main div.icon a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .icon img,
#outer #main .index .icon img {
  border: none !important;
  max-width: 100% !important;
}

#outer #main .icon .icon,
#outer #main .icon span.icon,
#outer #main div.icon span {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: rgba(233, 226, 208, 0.06) !important;
  box-shadow: none !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.08) !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
  color: rgba(233, 226, 208, 0.45) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 11.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.04em !important;
  line-height: 2.2 !important;
  text-transform: lowercase !important;
  text-align: left !important;
  overflow: hidden !important;
}

#outer #main .reading h4.viewed .actions,
#outer #main .reading h4.viewed span.actions {
  display: inline-flex !important;
  vertical-align: middle !important;
  margin: 0 0 0 0.6em !important;
  font-size: 1em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .primary.header,
#outer #main .home .primary.header {
  display: block !important;
  position: relative !important;
  float: none !important;
  clear: both !important;
  min-height: 64px !important;
  margin: 0 0 1.6em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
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
  border-radius: 16px !important;
  background: #2A2F3A !important;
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
  border-radius: 16px !important;
}

#outer #main .primary.header h2.heading,
#outer #main .home .header h2.heading,
#outer #main .user.home .primary.header h2.heading,
#outer #main .collection .primary.header h2.heading,
#outer #main .primary.header h2 {
  display: flex !important;
  align-items: center !important;
  min-height: 64px !important;
  margin: 0 0 0 82px !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main .primary.header .landmark,
#outer #main .primary.header h3.landmark.heading {
  display: block !important;
  height: 0 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  opacity: 0 !important;
  overflow: hidden !important;
}

#outer #main .home .header .userstuff,
#outer #main .home .header dl.stats,
#outer #main .home .header .type {
  clear: both !important;
  margin-left: 82px !important;
}

#outer #main .primary.header ul.actions,
#outer #main .home .header ul.actions {
  clear: both !important;
  justify-content: flex-start !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
}

#outer #main .user.home .listbox,
#outer #main .home .listbox,
#outer #main .collection .listbox {
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-height: 0 !important;
}

.listbox,
.listbox .index,
#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main fieldset fieldset.listbox {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 2.5em !important;
  overflow: visible !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > h4.heading {
  display: block !important;
  margin: 0 0 0.8em !important;
  color: #F2EBD9 !important;
}

#outer #main .listbox .heading a {
  color: #F2EBD9 !important;
}

#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  box-shadow: none !important;
  padding: 0 !important;
}

#outer #main .listbox > .index > li:not(.blurb):not(.hidden),
#outer #main .listbox > .index > li:nth-child(odd):not(.blurb):not(.hidden),
#outer #main .listbox > .index > li:nth-child(even):not(.blurb):not(.hidden) {
  display: inline-block !important;
  margin: 0 1.6em 0.5em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.9em !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a {
  color: #E9E2D0 !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a:hover {
  color: #F7CD92 !important;
}

#outer #main .listbox .actions,
#outer #main .listbox p.actions,
#outer #main .listbox ul.actions {
  padding: 0 !important;
  margin: 0.6em 0 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .listbox .index li.blurb {
  display: block !important;
  margin: 0 0 0 9px !important;
}

#outer #main dl.index dt {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.75em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  padding-bottom: 0.5em !important;
  margin-bottom: 0.5em !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.6em 0 !important;
  margin: 0 auto 2.8em !important;
  max-width: 44em !important;
  overflow: visible !important;
}

#outer #main dl.meta:before,
#outer #main dl.meta:after {
  display: none !important;
  content: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 14em !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.55em 1.6em 0.4em 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
  color: rgba(233, 226, 208, 0.35) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  line-height: 1.8 !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta dt a {
  color: rgba(233, 226, 208, 0.35) !important;
  border: none !important;
}

#outer #main dl.meta > dd,
#outer #main dl.meta dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.35em 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 2 !important;
  color: rgba(233, 226, 208, 0.85) !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.meta dd a {
  color: #E9E2D0 !important;
}

#outer #main dl.meta dd a:hover {
  color: #F7CD92 !important;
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

#outer #main dl.meta dd.series .series,
#outer #main dl.meta dd.series .position {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
}

#outer #main dl.meta dl.stats {
  float: none !important;
  clear: none !important;
  display: block !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
  white-space: normal !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dt.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  border: none !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  font-size: 0.68em !important;
  color: rgba(233, 226, 208, 0.35) !important;
  margin: 0 0.35em 0 0 !important;
  line-height: 2 !important;
  white-space: nowrap !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.meta dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  border: none !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  font-size: 0.74em !important;
  margin: 0 1.3em 0 0 !important;
  color: rgba(233, 226, 208, 0.6) !important;
  line-height: 2 !important;
  white-space: nowrap !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta dl.stats dd:after,
#outer #main .blurb dl.stats dd:after,
#outer #main dl.stats dd:after {
  content: " " !important;
  display: inline !important;
  white-space: normal !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos,
#outer #main dl.statistics .kudos {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0 !important;
}

#outer #main.works-show ul.work.navigation.actions,
#outer #main.chapters-show ul.work.navigation.actions,
#outer #main ul.work.navigation.actions {
  justify-content: center !important;
  max-width: 48em !important;
  margin: 0 auto 1.6em !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  float: none !important;
  clear: both !important;
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-end !important;
  column-gap: 0.35em !important;
  width: auto !important;
  margin: 0 0 1.75em 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: block !important;
  margin: 0 0 0.35em !important;
}

#workskin,
#outer #main #workskin {
  box-sizing: border-box !important;
  max-width: 33em !important;
  margin: 0 auto !important;
  padding: 0 0 3em !important;
  font-size: 1.15em !important;
  background: transparent !important;
  border: none !important;
}

#outer #main #work-skin,
#outer #main div.work {
  background: transparent !important;
  border: none !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff blockquote,
#outer #main .chapter .userstuff p {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
}

#outer #main #workskin .userstuff {
  line-height: 2.08 !important;
  color: rgba(233, 226, 208, 0.88) !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: rgba(233, 226, 208, 0.88);
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  margin: 2em 0 !important;
  padding: 0 0 0 1.8em !important;
  background: transparent !important;
  border: none !important;
  border-left: 1px solid rgba(242, 185, 107, 0.4) !important;
  border-radius: 0 !important;
  color: rgba(233, 226, 208, 0.68) !important;
  font-style: italic !important;
}

#outer #main .userstuff hr,
#outer #main #workskin .userstuff hr {
  border: 0 !important;
  width: 7em !important;
  height: 16px !important;
  margin: 3em auto !important;
  background: transparent !important;
  background-image: radial-gradient(circle at 12% 50%, rgba(242, 185, 107, 0.95) 2.5px, rgba(242, 185, 107, 0.2) 5px, rgba(0, 0, 0, 0) 8px),
    radial-gradient(circle at 50% 50%, rgba(242, 185, 107, 0.95) 2.5px, rgba(242, 185, 107, 0.2) 5px, rgba(0, 0, 0, 0) 8px),
    radial-gradient(circle at 88% 50%, rgba(242, 185, 107, 0.95) 2.5px, rgba(242, 185, 107, 0.2) 5px, rgba(0, 0, 0, 0) 8px) !important;
}

#outer #main .userstuff hr:after {
  content: none !important;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp,
#workskin .userstuff tt,
#outer #main .userstuff pre,
#outer #main .userstuff code {
  background: rgba(233, 226, 208, 0.07) !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.08) !important;
  border-radius: 6px !important;
  padding: 0.2em 0.45em !important;
}

#workskin .userstuff pre,
#outer #main .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th,
#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th {
  background: transparent !important;
  color: #E9E2D0 !important;
  border-color: rgba(233, 226, 208, 0.08) !important;
}

#workskin .userstuff img {
  max-width: 100% !important;
  height: auto !important;
}

#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4,
#outer #main .userstuff h5,
#outer #main .userstuff h6 {
  display: block !important;
  text-align: left !important;
  color: #F2EBD9 !important;
  margin: 1.4em 0 0.6em !important;
}

#outer #main #workskin .preface,
#outer #main #workskin div.preface,
#outer #main div.afterword,
#outer #main #workskin .chapter .preface {
  margin: 0 0 2em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  float: none !important;
}

#outer #main #workskin .chapter .preface,
#outer #main #workskin .chapter .preface.group {
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
  margin: 2.6em 0 1.6em !important;
  padding: 2em 0 0 !important;
}

#outer #main #workskin .preface .module,
#outer #main #workskin div.preface .module {
  float: none !important;
  width: auto !important;
  min-height: 0 !important;
}

#outer #main #workskin .preface h2.title,
#outer #main #workskin .preface .title,
#outer #main #workskin .chapter h3.title,
#outer #main #workskin .chapter .title {
  display: block !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  text-align: center !important;
  font-size: 1.8em !important;
  line-height: 1.32 !important;
  color: #F2EBD9 !important;
  background: none !important;
  border: none !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  text-shadow: 0 0 26px rgba(242, 185, 107, 0.3) !important;
  overflow-wrap: anywhere !important;
}

#outer #main #workskin .chapter h3.title,
#outer #main #workskin .chapter .title {
  font-size: 1.35em !important;
  margin: 0 0 1.4em !important;
  text-shadow: none !important;
}

#outer #main #workskin .preface .title a,
#outer #main #workskin .chapter .title a {
  background: none !important;
  border: none !important;
  color: #F2EBD9 !important;
  text-decoration: none !important;
}

#outer #main #workskin .preface .title a:hover,
#outer #main #workskin .chapter .title a:hover {
  color: #F2B96B !important;
}

#outer #main #workskin .preface .title img {
  width: 14px !important;
  height: 14px !important;
  vertical-align: middle !important;
  opacity: 0.7 !important;
}

#outer #main #workskin .preface .byline,
#outer #main #workskin .preface h3.byline {
  display: block !important;
  text-align: center !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 0.95em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.6) !important;
  border: none !important;
  margin: 0.4em 0 2.8em !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .byline a {
  color: rgba(233, 226, 208, 0.75) !important;
  border: none !important;
}

#outer #main #workskin .preface .byline a:hover {
  color: #F7CD92 !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .end.notes.module,
#outer #main #workskin .preface div.series,
#outer #main #workskin .preface div.children,
#outer #main #workskin .preface div.associations {
  background: rgba(233, 226, 208, 0.045) !important;
  border: none !important;
  border-radius: 14px !important;
  padding: 1.3em 1.6em !important;
  margin: 0 0 1.4em !important;
  min-height: 0 !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .preface div.series h3.heading,
#outer #main #workskin .preface div.children h3.heading {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.07em !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  color: rgba(242, 185, 107, 0.7) !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0.95em !important;
  font-style: italic !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main #workskin .preface .jump,
#outer #main #workskin div.preface .jump {
  margin: 0.9em 0 0 !important;
  padding: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.04em !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main #workskin .preface .jump a {
  color: rgba(242, 185, 107, 0.8) !important;
}

#outer #main #workskin .preface div.series ul,
#outer #main #workskin .preface div.children ul,
#outer #main #workskin .preface div.associations ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main #workskin .preface div.series li,
#outer #main #workskin .preface div.series span,
#outer #main #workskin .preface div.children li,
#outer #main #workskin .preface div.children span,
#outer #main #workskin .preface div.associations li {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.9 !important;
  color: rgba(233, 226, 208, 0.75) !important;
}

#outer #main #workskin .preface div.series a,
#outer #main #workskin .preface div.children a,
#outer #main #workskin .preface span.series a {
  color: #F2B96B !important;
}

#workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#workskin div.userstuff.module > p:first-of-type:first-letter {
  float: left;
  margin: 0.08em 0.15em 0 0;
  padding: 0;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-size: 3.7em;
  line-height: 0.84;
  font-weight: normal;
  color: #F2B96B;
  background: none;
  border: none;
  text-shadow: 0 0 26px rgba(242, 185, 107, 0.4);
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .userstuff[role="article"],
#outer #main #workskin .chapter .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main #workskin h3.landmark.heading {
  font-size: 0 !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  opacity: 0 !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#feedback,
#feedback div,
#comments_placeholder,
#add_comment,
#add_comment_placeholder {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #feedback,
#outer #main .feedback {
  box-sizing: border-box !important;
  max-width: 40em !important;
  margin: 3.6em auto 0 !important;
  clear: both !important;
}

#outer #main .feedback > ul.actions,
#outer #main #feedback > ul.actions {
  justify-content: center !important;
  margin: 0 0 1em !important;
}

#outer #main #kudos {
  margin: 0 !important;
}

#outer #main p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2.4em 0 !important;
  padding: 1.4em 0 !important;
  color: rgba(233, 226, 208, 0.6) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.93em !important;
  line-height: 2 !important;
  text-align: left !important;
}

#outer #main p.kudos:before,
#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "♥" !important;
  display: block !important;
  margin-bottom: 0.7em !important;
  color: #F2B96B !important;
  font-size: 0.95em !important;
  text-shadow: 0 0 16px rgba(242, 185, 107, 0.5) !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander,
#outer #main .kudos_collapser {
  color: rgba(233, 226, 208, 0.8) !important;
  background: none !important;
  border: none !important;
  padding: 0 !important;
  font: inherit !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #F2B96B !important;
  text-decoration: underline !important;
}

#outer #main #kudos_message,
#outer #main .kudos_notice,
#outer #main .kudos_error {
  margin: 0.6em 0 !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main .comment.form,
#outer #main form.new_comment,
#outer #main form.comment,
#outer #main .inbox .comment {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .comment_form fieldset,
#outer #main .dynamic fieldset,
#outer #main form.new_comment:has(input[value="inbox"]) fieldset {
  display: block !important;
  background: rgba(233, 226, 208, 0.045) !important;
  border: none !important;
  border-radius: 16px !important;
  padding: 1.5em 1.7em !important;
  margin: 0 0 1.4em !important;
}

#outer #main .post.comment fieldset dl,
#outer #main .post.comment dl,
#outer #main .post.comment dt,
#outer #main .post.comment dd {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .post.comment dd {
  margin: 0 0 0.8em !important;
}

#outer #main .post.comment dt {
  padding: 0.6em 0 0.25em !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main .post.comment h4.heading a {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 1.25em !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: rgba(242, 185, 107, 0.9) !important;
}

#outer #main .post.comment h4.heading select {
  display: inline-block !important;
  width: auto !important;
  margin: 0 0.4em !important;
  font-size: 1em !important;
  padding: 0.25em 2em 0.25em 0.8em !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0.3em 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #main .post.comment p.footnote {
  margin: 0 0 0.4em !important;
  font-size: 0.75em !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form {
  display: block !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 0.4em 0 0 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  width: 100% !important;
  max-width: 24em !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment .character_counter {
  float: none !important;
  clear: both !important;
  margin: 0.3em 0 0 !important;
  text-align: right !important;
}

#outer #main .post.comment p.submit,
#outer #main .post.comment p.submit.actions,
#outer #main form.new_comment p.submit,
#outer #main form.new_comment p.submit.actions,
#outer #main .comment_form p.submit {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-end !important;
  align-items: center !important;
  column-gap: 0.4em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.8em 0 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment p.submit a,
#outer #main .post.comment p.submit a#comment_cancel,
#outer #main .post.comment p.submit a.cancel {
  display: inline-block !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.74em !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  padding: 0.55em 1.25em !important;
  cursor: pointer !important;
}

#outer #main .post.comment p.submit a:hover {
  color: #E9E2D0 !important;
  border-color: rgba(233, 226, 208, 0.4) !important;
  text-decoration: none !important;
}

#outer #main .post.comment p.notice {
  margin: 0 0 0.8em !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main .thread .even,
#outer #main .thread .odd {
  background: transparent !important;
  background-image: none !important;
  list-style: none !important;
}

#outer #main ol.thread,
#outer #main ul.thread {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 0 0 1.4em !important;
  padding: 0 0 0 1em !important;
  border-left: 1px solid rgba(233, 226, 208, 0.08) !important;
}

#outer #main ol.thread > li:not(.comment),
#outer #main ul.thread > li:not(.comment) {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  display: block !important;
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.09) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.7em 0 1.7em 38px !important;
  margin: 0 !important;
  overflow: visible !important;
}

#outer #main li.comment:before {
  content: "" !important;
  position: absolute !important;
  left: 4px !important;
  top: 2em !important;
  width: 11px !important;
  height: 11px !important;
  border-radius: 50% !important;
  background-image: radial-gradient(circle at 38% 32%, #FFE9BD 0, #F2B96B 60%, #C98A3F 100%) !important;
  box-shadow: 0 0 12px 3px rgba(242, 185, 107, 0.3) !important;
  border: none !important;
}

#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment.unread:before,
#outer #main .inbox li.unread:before {
  box-shadow: 0 0 14px 5px rgba(242, 185, 107, 0.55), 0 0 40px 14px rgba(242, 185, 107, 0.15) !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  display: block !important;
  clear: none !important;
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 0.8rem 0 !important;
  color: rgba(242, 185, 107, 0.9) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 1em !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: rgba(242, 185, 107, 0.9) !important;
  border: none !important;
}

#outer #main li.comment .byline a:hover {
  color: #F7CD92 !important;
}

#outer #main li.comment .byline .parent,
#outer #main li.comment .byline .parent a {
  color: rgba(233, 226, 208, 0.55) !important;
}

#outer #main li.comment .byline .unreviewed,
#outer #main li.comment .byline .status {
  color: rgba(233, 226, 208, 0.45) !important;
  font-style: normal !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main li.comment p.edited,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  width: auto !important;
  margin: 0.3rem 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: rgba(233, 226, 208, 0.3) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.04em !important;
  font-size: 0.7em !important;
  font-style: normal !important;
  line-height: 1.5 !important;
}

#outer #main li.comment p.edited {
  clear: both !important;
  margin-top: 0.6rem !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  display: block !important;
  width: 54px !important;
  height: 54px !important;
  margin: 0 1rem 0.5rem 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: none !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 54px !important;
  height: 54px !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.comment .icon .anonymous,
#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon span.icon {
  display: block !important;
  width: 54px !important;
  height: 54px !important;
  border-radius: 50% !important;
  background: rgba(233, 226, 208, 0.07) !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: normal !important;
  color: rgba(233, 226, 208, 0.85) !important;
  font-size: 0.95em !important;
  line-height: 1.95 !important;
}

#outer #main li.comment .userstuff p + p {
  margin-top: 0.7em !important;
}

#outer #main li.comment .userstuff blockquote {
  margin: 0.8em 0 !important;
  padding-left: 1.2em !important;
  overflow: visible !important;
}

#outer #main li.comment > p,
#outer #main li.comment p.message,
#outer #main li.comment p.email,
#outer #main li.comment p.ip {
  clear: both !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.85em !important;
}

#outer #main li.comment .actions,
#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  margin: 1.1rem 0 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label,
#outer #main ol.comment.index ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  column-gap: 0.5em !important;
  cursor: pointer !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"] {
  width: 13px !important;
  height: 13px !important;
  min-width: 13px !important;
  margin: 0 !important;
  border-radius: 4px !important;
}

#outer #main li.comment ul.actions label:hover input[type="checkbox"] {
  border-color: #23272F !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: visible !important;
}

#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main .toggled {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #reply-to-comment,
#outer #main .dynamic:not(.hidden) {
  clear: both !important;
}

#outer #main #comments_placeholder .pagination {
  margin: 1.4em auto !important;
}

#outer #main.filtered .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters,
#outer #main .filters {
  box-sizing: border-box !important;
  font-size: 0.92em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-left: 2px solid rgba(214, 178, 122, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.4em 0 0.4em 1.4em !important;
  color: #E9E2D0 !important;
}

form.filters {
  margin-top: 1.2em;
}

#outer #main form.filters.filtering,
#outer #main .filtering form.filters,
#outer #main .filtering .filters {
  background: #2A2F3A !important;
  border-left: 1px solid rgba(233, 226, 208, 0.16) !important;
  box-shadow: 0 0 60px rgba(0, 0, 0, 0.6) !important;
  padding: 1em 1.2em 1.4em !important;
}

.inbox {
  float: left;
  clear: left;
  box-sizing: border-box;
}

#outer #main.inbox-show form.inbox,
#outer #main.inbox-show #inbox-form {
  margin-top: 1.2em !important;
}

#outer #main.inbox-show #reply-to-comment,
#outer #main.inbox-show .dynamic {
  clear: both !important;
}

#outer #main.inbox-show form.inbox fieldset.comments {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.inbox-show ol.comment.index {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.08) !important;
  margin: 1em 0 !important;
  padding: 0.9em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.35em !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 0 0.35em !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main fieldset.actions a,
#outer #main fieldset.actions a.check_all,
#outer #main fieldset.actions a.check_none {
  display: inline-block !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.6) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.74em !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  padding: 0.55em 1.25em !important;
  cursor: pointer !important;
}

#outer #main fieldset.actions a:hover {
  color: #E9E2D0 !important;
  border-color: rgba(233, 226, 208, 0.4) !important;
  text-decoration: none !important;
}

.heading,
.filters .expander,
.filters ul,
.filters li,
.filters ul.actions,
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
}

.filters,
.filters .heading,
.filters legend,
.filters label,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters li,
#outer #main .filters a {
  color: #E9E2D0 !important;
}

#outer #main .filters dl,
#outer #main #work-filters dl,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters dl {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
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
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .filters .submit,
#outer #main .filters dd.submit.actions,
#outer #main #work-filters .submit.actions {
  margin: 0 0 1.2em !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main .filters .submit input,
#outer #main .filters input[type="submit"] {
  width: 100% !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0.6em 1em !important;
  text-align: center !important;
  white-space: normal !important;
}

#outer #main #inbox-filters dl > dt,
#outer #main .filters dt.sort,
#outer #main .filters dd.sort,
#outer #main .filters dt.search,
#outer #main .filters dt.autocomplete,
#outer #main .filters dt.language,
#outer #main .filters dt.bookmarker,
#outer #main .filters .range dt {
  padding: 0.6em 0 0.25em !important;
  border: none !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
}

#outer #main .filters dt.sort label,
#outer #main .filters dt.search label,
#outer #main .filters dt.autocomplete label,
#outer #main .filters dt.language label,
#outer #main .filters .range dt label {
  font-size: 1em !important;
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 1.8em 0 0.4em !important;
  padding: 0 0 0.35em !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.1) !important;
}

#outer #main .filters .sort + .heading {
  margin-top: 1.4em !important;
}

#outer #main .filters .heading h4,
#outer #main .filters h4.heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  display: inline !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.2em !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: normal !important;
  color: #F2EBD9 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters .filter-toggle,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  margin: 0.2em 0 0 !important;
  padding: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main .filters .filter-toggle .landmark {
  display: inline !important;
  font-size: 0 !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .expander {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0.5em 0 0.5em 1.2em !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  position: relative !important;
  color: rgba(233, 226, 208, 0.7) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  text-align: left !important;
  white-space: normal !important;
  cursor: pointer !important;
}

#outer #main .filters .expander:before,
#outer #main #work-filters .expander:before {
  content: "" !important;
  position: absolute !important;
  left: 0 !important;
  top: 0.95em !important;
  width: 5px !important;
  height: 5px !important;
  border-right: 1.5px solid rgba(242, 185, 107, 0.8) !important;
  border-bottom: 1.5px solid rgba(242, 185, 107, 0.8) !important;
  transform: rotate(-45deg) !important;
}

#outer #main .filters .expanded .expander:before,
#outer #main #work-filters .expanded .expander:before {
  transform: rotate(45deg) !important;
  top: 0.8em !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters .expander:focus {
  color: #F7CD92 !important;
  background: none !important;
  outline: none !important;
}

#outer #main .filters .expandable,
#outer #main .filters dd.expandable,
#outer #main .filters .group dd.autocomplete,
#outer #main .filters dd.tags {
  margin: 0 0 0.4em !important;
  padding: 0 0 0 1.2em !important;
}

#outer #main .filters .expandable ul,
#outer #main #work-filters .expandable ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .filters li,
#outer #main #work-filters li,
#outer #main #inbox-filters li {
  display: block !important;
  margin: 0 0 0.25em !important;
  padding: 0 !important;
  line-height: 1.5 !important;
}

#outer #main .filters input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"] {
  position: relative !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  width: 14px !important;
  height: 14px !important;
  min-width: 14px !important;
  margin: 0 0.5em 0 0 !important;
  vertical-align: text-bottom !important;
  border-radius: 4px !important;
}

#outer #main .filters input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  color: rgba(233, 226, 208, 0.75) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: 0.01em !important;
  cursor: pointer !important;
}

#outer #main .filters input:checked + .indicator + span,
#outer #main .filters input:checked ~ span,
#outer #main #inbox-filters input:checked ~ span {
  color: #F7CD92 !important;
  font-weight: normal !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count {
  margin-left: 0.3em !important;
  font-size: 0.85em !important;
  color: rgba(233, 226, 208, 0.35) !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  width: 100% !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  font-size: 0.9em !important;
}

#outer #main .filters .range dd,
#outer #main .filters .more dd.search,
#outer #main .filters .more dt.search {
  margin: 0 0 0.4em !important;
}

#outer #main .filters .warning {
  font-weight: normal !important;
}

#outer #main .filters .symbol.question,
#outer #main .filters a.question {
  margin-left: 0.4em !important;
  font-size: 0.7em !important;
  vertical-align: middle !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  float: none !important;
  width: auto !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#stat_chart,
#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions,
#outer #main.stats-index > h3.heading {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 2rem !important;
  padding: 0.6em 2em !important;
  background: #2A2F3A !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  overflow: visible !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 14px 1.5em 14px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  line-height: 1 !important;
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
  overflow: visible !important;
  width: auto !important;
  margin: 0 !important;
  padding: 14px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
  text-align: right !important;
  color: #F7CD92 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: normal !important;
  font-size: 1.7em !important;
  line-height: 1 !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  max-width: none !important;
  margin: 0 0 1.4em !important;
}

#outer #main.stats-index > form fieldset,
#outer #main.stats-index > form p {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.6em !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index > form legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main.stats-index label,
#outer #main.stats-index form label {
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.8em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
}

#outer #main.stats-index select,
#outer #main.stats-index form select {
  width: auto !important;
  min-width: 8em !important;
  font-size: 0.85em !important;
}

#outer #main.stats-index ul.statistics,
#outer #main.stats-index .index,
#outer #main.stats-index ul {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.stats-index ul.statistics > li {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 0 2em !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  box-sizing: border-box !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  padding: 1rem 0 !important;
  margin: 0 !important;
  width: 100% !important;
  text-align: left !important;
  color: #E9E2D0 !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5,
#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index ul.statistics > li > h5 {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  text-transform: none !important;
  color: #F2EBD9 !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index .index h4 {
  font-size: 1.5em !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding-bottom: 0.3em !important;
  margin: 2rem 0 0.3rem !important;
}

#outer #main.stats-index ul.statistics > li > h5,
#outer #main.stats-index .index h5 {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.4) !important;
  margin: 0 0 0.6rem !important;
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
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 1.05em !important;
  color: rgba(233, 226, 208, 0.6) !important;
}

#outer #main.stats-index .index li > dl > dt a {
  color: #E9E2D0 !important;
  font-size: 1.05em !important;
}

#outer #main.stats-index .index li > dl > dt a:hover {
  color: #F7CD92 !important;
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
  padding: 0 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index dl.stats dt.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.04em !important;
  font-size: 10.5px !important;
  color: rgba(233, 226, 208, 0.3) !important;
  margin: 0 0.35em 0 0 !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  font-size: 11.5px !important;
  color: rgba(233, 226, 208, 0.6) !important;
  margin: 0 1.2em 0 0 !important;
}

#outer #main.stats-index dl.stats dd.kudos {
  color: rgba(242, 185, 107, 0.8) !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #2A2F3A !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
  overflow: visible !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  flex-wrap: wrap !important;
  column-gap: 0.5em !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 1.1em 1.5em 1.1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.95em !important;
  text-align: left !important;
  text-transform: none !important;
  letter-spacing: normal !important;
  overflow-wrap: anywhere !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 1.1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #E9E2D0 !important;
  text-decoration: none !important;
  font-size: 1.15em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(233, 226, 208, 0.45) !important;
  font-style: italic !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.66em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #2A2F3A !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  margin: 0 !important;
  padding: 0.95em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #E9E2D0 !important;
  text-decoration: none !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 1.05em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #F7CD92 !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  display: inline !important;
  margin-left: 0.8em !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 0.7em !important;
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
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages {
  order: 2 !important;
  float: none !important;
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
  border: none !important;
  box-shadow: none !important;
}

#outer #main .splash .module .heading,
#outer #main.home .module h3.heading,
#outer #main.home .module h4.heading {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.3em !important;
  color: #F2EBD9 !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding: 0 0 0.35em !important;
  margin: 0 0 0.8em !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a {
  background: transparent !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.95em !important;
  color: #E9E2D0 !important;
}

#outer #main .splash .favorite li a:hover {
  color: #F7CD92 !important;
}

#outer #main.home .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  margin: 0 !important;
  padding: 0 2em !important;
  list-style: none !important;
  background: #2A2F3A !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
}

#outer #main.home .browse li:last-child {
  border-bottom: none !important;
}

#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  padding: 1.05em 0 1.05em 2.8em !important;
  background: none !important;
  color: #E9E2D0 !important;
  text-decoration: none !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 20px !important;
  text-transform: none !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 24px !important;
  color: #F2B96B !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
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

#outer #main.home .browse li a:hover {
  color: #F7CD92 !important;
  text-decoration: underline !important;
}

#outer #main.home .browse p {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  color: rgba(233, 226, 208, 0.62) !important;
  max-width: 34em !important;
  margin: 0 0 2.2em 0 !important;
}

#outer #main .skins .icon,
#outer #main .skins p.icon,
#outer #main li.skin .icon,
#outer #main li.skin p.icon,
#outer #main .skin .icon img,
#outer #main .skins .icon img {
  display: none !important;
}

#outer #main table,
#outer #main table.index {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 14px !important;
  border-collapse: separate !important;
  border-spacing: 0 !important;
  color: #E9E2D0 !important;
  width: 100% !important;
  margin: 1em 0 1.6em !important;
  overflow: hidden !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.5em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.75em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main thead,
#outer #main tfoot {
  border: none !important;
}

#outer #main th,
#outer #main thead td,
#outer #main col.name,
th,
thead td {
  background: rgba(233, 226, 208, 0.04) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding: 0.7em 1em !important;
  color: rgba(233, 226, 208, 0.45) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.74em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  text-align: left !important;
}

#outer #main td,
td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.07) !important;
  padding: 0.7em 1em !important;
  color: #E9E2D0 !important;
  font-size: 0.92em !important;
  vertical-align: middle !important;
}

#outer #main tbody tr:last-child td {
  border-bottom: none !important;
}

#outer #main tbody tr:hover td {
  background: rgba(233, 226, 208, 0.03) !important;
}

#outer #main tfoot td {
  border-top: 1px solid rgba(233, 226, 208, 0.12) !important;
}

#outer #main td .actions,
#outer #main th .actions,
#outer #main td ul.actions {
  margin: 0 !important;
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
#outer .system.messages,
.notice,
.comment_notice,
.kudos_notice,
.flash.notice {
  background: rgba(242, 185, 107, 0.08) !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border: none !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  padding: 0.9em 1.3em !important;
  margin: 0 0 1.2em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.9em !important;
  line-height: 1.6 !important;
}

#outer #main .caution,
#outer #main .flash.caution,
.caution,
.flash.caution {
  background: rgba(242, 185, 107, 0.12) !important;
  color: #F7CD92 !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash,
.error,
.comment_error,
.kudos_error,
.flash.error,
.flash.alert {
  background: rgba(232, 152, 126, 0.1) !important;
  color: #E9E2D0 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #F7CD92 !important;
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

#outer #main .flash .submit.actions {
  text-align: left !important;
  margin: 0.6em 0 0 !important;
}

#outer #main ul.notes {
  background: rgba(233, 226, 208, 0.04) !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.08) !important;
  border-radius: 14px !important;
  box-shadow: none !important;
  color: #E9E2D0 !important;
  margin: 1em 0 !important;
  padding: 1.25em 1.75em !important;
  list-style: none !important;
}

#outer #main ul.notes li,
#outer #main ul.notes li a {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.92em !important;
  line-height: 1.7 !important;
}

#outer #main ul.notes li a {
  color: #F7CD92 !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #2A2F3A !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 16px !important;
  box-shadow: 0 30px 60px -30px rgba(0, 0, 0, 0.9) !important;
}

#modal .heading,
#outer #tos_prompt .heading,
#modal h2,
#modal h3 {
  color: #F2EBD9 !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding-bottom: 0.4em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #F7CD92 !important;
  text-decoration: underline !important;
}

#modal .actions,
#modal ul.actions,
#modal p.actions {
  background: transparent !important;
  border: none !important;
}

#modal .action,
#modal .actions a,
#modal .actions input,
#modal button {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(242, 185, 107, 0.3) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #F2B96B !important;
  text-transform: lowercase !important;
  font-size: 0.8em !important;
  padding: 0.5em 1.2em !important;
}

#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background: #F2B96B !important;
  color: #23272F !important;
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
  text-decoration: none !important;
  color: rgba(242, 185, 107, 0.7) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  vertical-align: middle !important;
}

#outer .symbol.question span,
#outer a.question span,
#outer .symbol span {
  display: inline-block !important;
  box-sizing: border-box !important;
  min-width: 1.5em !important;
  height: 1.5em !important;
  border: 1px solid rgba(242, 185, 107, 0.45) !important;
  border-radius: 50% !important;
  background: transparent !important;
  background-image: none !important;
  color: rgba(242, 185, 107, 0.8) !important;
  font-size: 0.72em !important;
  line-height: 1.4em !important;
  text-align: center !important;
  padding: 0 0.3em !important;
}

#outer a.question:hover span,
#outer .symbol.question a:hover span {
  background: #F2B96B !important;
  color: #23272F !important;
  border-color: #F2B96B !important;
}

#outer .blurb .symbol.question span,
#outer .required-tags .symbol.question span {
  border: none !important;
  min-width: 0 !important;
  height: auto !important;
  padding: 0 !important;
}

#outer .symbol img,
#outer .symbol.question a img,
#outer span.question img,
img[src*="lockblue"],
img[src*="lockred"] {
  filter: brightness(0) invert(88%) sepia(10%) saturate(300%) hue-rotate(350deg) !important;
}

#outer #main a.rss .symbol,
#outer #main a.rss span.symbol {
  display: none !important;
}

#footer,
#footer.region {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  color: rgba(233, 226, 208, 0.38) !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.08) !important;
  box-shadow: none !important;
  opacity: 0.72;
  padding: 3.5em 2.5em !important;
  margin: 2em 0 0 !important;
}

#footer:hover,
#footer:focus-within {
  opacity: 1;
}

#footer .landmark,
#footer h3.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
}

#footer > ul,
#footer ul.navigation,
#footer > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 3em !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  max-width: 64em !important;
  margin: 0 auto !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#footer li.module,
#footer ul.navigation > li {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  flex: 1 1 11em !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 0 2em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  display: block !important;
  color: rgba(233, 226, 208, 0.62) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
}

#footer ul.menu {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none !important;
}

#footer li,
#footer ul.menu li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.78em !important;
  line-height: 2 !important;
  letter-spacing: 0.02em !important;
}

#footer a,
#footer a:link,
#footer a:visited,
#footer .menu a,
#footer .menu li button,
#footer ul li form.button_to button {
  display: inline !important;
  text-decoration: none !important;
  border: none !important;
  background: none !important;
  background-image: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  line-height: 2 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  cursor: pointer !important;
}

#footer ul li form.button_to button {
  font-size: 1em !important;
}

#footer a:hover,
#footer .menu li button:hover {
  background: transparent !important;
  color: #F7CD92 !important;
  text-decoration: none !important;
}

#footer .menu li form.button_to,
#footer ul li form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .expandable.secondary.hidden:not([style*="display"]),
#outer #main .navigation.actions .secondary.hidden:not([style*="display"]),
#outer #main button.hidden:not([style*="display"]),
#outer #dashboard .hidden:not([style*="display"]),
#outer #dashboard .secondary.hidden:not([style*="display"]),
#header .hidden:not([style*="display"]),
#outer #main .hideme,
#outer #main .expandable.secondary[style*="display: none"],
#outer #main .expandable.secondary[style*="display:none"],
#outer #main ul.actions[style*="display: none"],
#outer #main ul.actions[style*="display:none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.actions li[style*="display:none"],
#outer #main .actions a[style*="display: none"],
#outer #main .actions a[style*="display:none"],
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"],
#outer #main ul[style*="display: none"],
#outer #main ul[style*="display:none"],
#outer #main dl[style*="display: none"],
#outer #main dl[style*="display:none"],
#outer #main fieldset[style*="display: none"],
#outer #main fieldset[style*="display:none"],
#outer #main span[style*="display: none"],
#outer #main span[style*="display:none"],
#outer #main a[style*="display: none"],
#outer #main a[style*="display:none"] {
  display: none !important;
}

#outer #main .landmark:not(.notice):not(dt):not(dd),
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main ul.landmark,
#outer #main .index .heading.landmark {
  display: block !important;
  font-size: 0 !important;
  line-height: 0 !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  color: transparent !important;
  opacity: 0 !important;
  overflow: hidden !important;
  clear: both !important;
}

#outer #main span.landmark,
#outer #main label.landmark,
#outer #main a.landmark {
  display: inline !important;
  height: auto !important;
  overflow: visible !important;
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

#outer #main li.blurb.draft,
#outer #main li.draft,
#outer #main li.comment.unread,
#outer #main .inbox li.unread {
  background: transparent !important;
  background-image: none !important;
}

#outer #main :has(#workskin),
#outer #main #workskin > *,
#outer #main .preview,
#outer #main #preview,
#outer #main div.draft,
#outer #main .draft > .userstuff,
#outer #main .unposted {
  background-color: transparent !important;
  background-image: none !important;
  color: #E9E2D0 !important;
}

#outer #main .clear {
  clear: both !important;
}

#outer #main li.blurb:before {
  box-shadow: none !important;
  filter: brightness(0.34) saturate(0.6) !important;
  opacity: 0.9 !important;
  z-index: 2 !important;
  transition: box-shadow 0.45s ease, transform 0.45s ease, filter 0.45s ease, opacity 0.45s ease !important;
}

#outer #main li.blurb:after {
  background: #2E333E !important;
  z-index: 3 !important;
}

#outer #main li.blurb:after {
  transition: background 0.45s ease, box-shadow 0.45s ease !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb .tags a.tag,
#outer #main li.blurb blockquote.userstuff,
#outer #main li.blurb .summary p {
  transition: color 0.45s ease, text-shadow 0.45s ease !important;
}

#outer #main li.blurb:hover:before {
  filter: brightness(1) saturate(1) !important;
  opacity: 1 !important;
  transform: scale(1.4) !important;
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FFF1D2 28%, #F7CD92 58%, #F2B96B 100%) !important;
  box-shadow: 0 0 26px 10px rgba(242, 185, 107, 0.8),
    0 0 70px 40px rgba(242, 185, 107, 0.35),
    0 0 120px 120px rgba(242, 185, 107, 0.12) !important;
}

#outer #main li.blurb:hover:after {
  background: #FFE9BD !important;
  box-shadow: 0 0 8px 2px rgba(242, 185, 107, 0.7) !important;
}

#outer #main ol.index > li.blurb:hover,
#outer #main ul.index > li.blurb:hover,
#outer #main li.blurb:hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(242, 185, 107, 0.18) 0, rgba(242, 185, 107, 0.06) 45%, rgba(242, 185, 107, 0) 78%) !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type {
  color: #F2EBD9 !important;
  background-image: radial-gradient(560px 200px at -42px -14px, #FFFFFF 0, #FFFAF0 12%, #F7F0E1 38%, #F2EBD9 70%, #F2EBD9 100%) !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: transparent !important;
  text-shadow: 0 0 15px rgba(242, 185, 107, 0.24) !important;
}

#outer #main li.blurb:hover h5.fandoms a {
  color: #F7CD92 !important;
}

#outer #main li.blurb:hover .tags a.tag {
  color: rgba(242, 235, 217, 0.75) !important;
}

#outer #main li.blurb:hover .tags li.relationships a.tag {
  color: #F7CD92 !important;
}

#outer #main li.blurb:hover .tags li.warnings a.tag {
  color: #F0A88E !important;
}

#outer #main li.blurb:hover blockquote.userstuff,
#outer #main li.blurb:hover .summary p {
  color: #F2EBD9 !important;
}

#outer #main li.blurb > .header:before,
#outer #main li.blurb > .header.module:before {
  content: "" !important;
  position: absolute !important;
  left: -8px !important;
  top: -201px !important;
  width: 14px !important;
  height: 480px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  background: transparent !important;
  background-image: linear-gradient(180deg, rgba(255, 241, 210, 0) 0, rgba(255, 241, 210, 0.03) 10%, rgba(255, 241, 210, 0.09) 20%, rgba(255, 241, 210, 0.2) 29%, rgba(255, 241, 210, 0.4) 37%, rgba(255, 241, 210, 0.68) 44%, rgba(255, 241, 210, 0.94) 49%, rgba(255, 241, 210, 1) 50%, rgba(255, 241, 210, 0.94) 51%, rgba(255, 241, 210, 0.68) 56%, rgba(255, 241, 210, 0.4) 63%, rgba(255, 241, 210, 0.2) 71%, rgba(255, 241, 210, 0.09) 80%, rgba(255, 241, 210, 0.03) 90%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(242, 185, 107, 0.5) 0, rgba(242, 185, 107, 0.28) 30%, rgba(242, 185, 107, 0.1) 60%, rgba(242, 185, 107, 0.02) 85%, rgba(242, 185, 107, 0) 100%) !important;
  background-size: 2px 100%, 100% 100% !important;
  background-position: 6px 0, 0 0 !important;
  background-repeat: no-repeat !important;
  opacity: 0 !important;
  transition: opacity 0.55s ease !important;
  z-index: 0 !important;
}

#outer #main li.blurb:hover > .header:before,
#outer #main li.blurb:hover > .header.module:before {
  opacity: 1 !important;
}

#outer #main li.bookmark.blurb > .header:before,
#outer #main li.bookmark.blurb > .header.module:before {
  top: -223px !important;
}

#outer #main li.user.blurb:not(.short) > .header:before,
#outer #main li.pseud.blurb > .header:before,
#outer #main li.collection.blurb > .header:before,
#outer #main li.skin.blurb > .header:before,
#outer #main li.tagset.blurb > .header:before {
  left: -48px !important;
}

#outer #main li.user.short.blurb:hover:before {
  transform: scale(1.2) !important;
  box-shadow: 0 0 14px 5px rgba(242, 185, 107, 0.45),
    0 0 38px 18px rgba(242, 185, 107, 0.15),
    0 0 70px 55px rgba(242, 185, 107, 0.05) !important;
}

#outer #main li.user.short.blurb > .header:before,
#outer #main li.user.short.blurb > .header.module:before {
  top: -91px !important;
  height: 260px !important;
}

#outer #main li.user.short.blurb:hover > .header:before,
#outer #main li.user.short.blurb:hover > .header.module:before {
  opacity: 0.5 !important;
}

#outer #main ol.index > li.user.short.blurb:hover,
#outer #main ul.index > li.user.short.blurb:hover,
#outer #main li.user.short.blurb:hover {
  background-image: none !important;
}

#outer #main li.comment:before {
  box-shadow: none !important;
  filter: brightness(0.34) saturate(0.6) !important;
  opacity: 0.9 !important;
  transition: box-shadow 0.4s ease, transform 0.4s ease, filter 0.4s ease, opacity 0.4s ease !important;
}

#outer #main li.comment.unread:before,
#outer #main .inbox li.unread:before {
  filter: brightness(1) saturate(1) !important;
  opacity: 1 !important;
  box-shadow: 0 0 12px 3px rgba(242, 185, 107, 0.45) !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline,
#outer #main li.comment .byline a,
#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff p {
  transition: color 0.4s ease, text-shadow 0.4s ease !important;
}

#outer #main li.comment:hover:not(:has(li.comment:hover)):before {
  filter: brightness(1) saturate(1) !important;
  opacity: 1 !important;
  transform: scale(1.5) !important;
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FFF1D2 30%, #F7CD92 60%, #F2B96B 100%) !important;
  box-shadow: 0 0 14px 5px rgba(242, 185, 107, 0.8),
    0 0 40px 18px rgba(242, 185, 107, 0.3),
    0 0 70px 50px rgba(242, 185, 107, 0.1) !important;
}

#outer #main li.comment:hover > h4.heading,
#outer #main li.comment:hover > h4.heading a,
#outer #main li.comment:hover > .byline a {
  color: #FFE9BD !important;
  text-shadow: 0 0 18px rgba(242, 185, 107, 0.6) !important;
}

#outer #main li.comment:hover > blockquote.userstuff,
#outer #main li.comment:hover > blockquote.userstuff p {
  color: #F2EBD9 !important;
}

#outer #main.dashboard > h2.heading,
#outer #main.dashboard .primary.header h2.heading {
  position: relative !important;
  margin-bottom: 0.9em !important;
  transition: color 0.5s ease, text-shadow 0.5s ease !important;
}

#outer #main.dashboard > h2.heading:before,
#outer #main.dashboard .primary.header h2.heading:before,
#outer #main.dashboard > h2.heading:after,
#outer #main.dashboard .primary.header h2.heading:after {
  content: "" !important;
  display: block !important;
  width: 100% !important;
  height: 60px !important;
  padding: 0 !important;
  border: none !important;
  background-color: transparent !important;
  background-repeat: no-repeat !important;
}

#outer #main.dashboard > h2.heading:after,
#outer #main.dashboard .primary.header h2.heading:after {
  margin: 24px 0 0 !important;
  background-image: radial-gradient(ellipse 144.71% 86.3px at 64.24% -76.8px, transparent 98.55%, #555 99.25%, #555 100.75%, transparent 101.45%),
    radial-gradient(ellipse 217.16% 239px at 52.06% 240px, transparent 99.48%, #555 99.73%, #555 100.27%, transparent 100.52%),
    radial-gradient(ellipse 230.81% 227.6px at 51% -221.2px, transparent 99.45%, #555 99.71%, #555 100.29%, transparent 100.55%),
    radial-gradient(ellipse 235.68% 236px at 50% 237px, transparent 99.47%, #555 99.72%, #555 100.28%, transparent 100.53%),
    radial-gradient(ellipse 234.04% 174.7px at 50% -169.9px, transparent 99.28%, #555 99.63%, #555 100.37%, transparent 100.72%),
    radial-gradient(ellipse 199.43% 134.9px at 42.94% 135.9px, transparent 99.07%, #555 99.52%, #555 100.48%, transparent 100.93%),
    radial-gradient(ellipse 172.68% 143.6px at 49.33% -136.5px, transparent 99.13%, #555 99.55%, #555 100.45%, transparent 100.87%),
    radial-gradient(ellipse 194.51% 101.5px at 57.64% 102.5px, transparent 98.77%, #555 99.36%, #555 100.64%, transparent 101.23%),
    radial-gradient(ellipse 203.68% 161.7px at 43.61% -154.7px, transparent 99.23%, #555 99.6%, #555 100.4%, transparent 100.77%),
    radial-gradient(ellipse 150.95% 130.1px at 42.02% 131.1px, transparent 99.04%, #555 99.5%, #555 100.5%, transparent 100.96%),
    radial-gradient(ellipse 138.59% 139.3px at 53.16% -128.1px, transparent 99.1%, #555 99.53%, #555 100.47%, transparent 100.9%),
    radial-gradient(ellipse 181.18% 151.2px at 61.13% 152.2px, transparent 99.17%, #555 99.57%, #555 100.43%, transparent 100.83%),
    radial-gradient(ellipse 236.34% 274px at 50% -267px, transparent 99.54%, #555 99.76%, #555 100.24%, transparent 100.46%),
    radial-gradient(ellipse 1063.41% 175.5px at 227.15% 176.5px, transparent 99.29%, #555 99.63%, #555 100.37%, transparent 100.71%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 16.9%, #555 35%, #555 65%, transparent 83.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -7.6%, #555 23.8%, #555 76.2%, transparent 107.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -27.5%, #555 14.8%, #555 85.2%, transparent 127.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -12.3%, #555 21.7%, #555 78.3%, transparent 112.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 5.3%, #555 29.7%, #555 70.3%, transparent 94.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 9.7%, #555 31.7%, #555 68.3%, transparent 90.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -18.5%, #555 18.9%, #555 81.1%, transparent 118.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 12.6%, #555 33%, #555 67%, transparent 87.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 1.7%, #555 28%, #555 72%, transparent 98.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -42.4%, #555 8%, #555 92%, transparent 142.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -2.7%, #555 26%, #555 74%, transparent 102.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 5%, #555 29.5%, #555 70.5%, transparent 95%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 5.6%, #555 29.8%, #555 70.2%, transparent 94.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -4.9%, #555 25%, #555 75%, transparent 104.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -59.1%, #555 0.4%, #555 99.6%, transparent 159.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 5.42% 10.5px, 10.01% 8.7px, 8.96% 7.4px, 9.1% 7.2px, 6.79% 5.8px, 6.15% 7.3px, 7.56% 8px, 4.74% 6.3px, 7.22% 8px, 7.83% 11.6px, 9.14% 12.2px, 7.59% 10.5px, 10.54% 8px, 1.5% 5.8px, 1px 3.7px, 6.1px 6.1px, 1.8px 4.7px, 5.8px 5.8px, 1px 3.9px, 5.2px 5.2px, 0.7px 3.5px, 4.6px 4.6px, 0.9px 6.8px, 5.4px 5.4px, 1.3px 4px, 5.2px 5.2px, 1.4px 5.1px, 5.3px 5.3px, 0.8px 5.8px, 4.9px 4.9px, 1px 4.1px, 5.6px 5.6px, 1.5px 6.2px, 6px 6px, 1px 4.2px, 4.7px 4.7px, 1px 2.6px, 5.4px 5.4px, 1.2px 3.2px, 5.8px 5.8px, 0.6px 6.7px, 4.7px 4.7px, 1px 6.4px, 5.8px 5.8px, 1.1px 2.9px, 4.8px 4.8px, 1.3px 3.3px, 5.2px 5.2px, 1.3px 5.8px, 5.5px 5.5px, 1px 5.5px, 5.3px 5.3px, 0.5px 5.3px, 5.5px 5.5px, 1px 2.7px, 4.5px 4.5px !important;
  background-position: -0.1% 25.9px, 5.72% 25.3px, 16.45% 30.9px, 26.13% 26.2px, 35.05% 31.4px, 41.85% 28.4px, 48.95% 33.4px, 55.24% 29.2px, 61.63% 28.9px, 69.68% 24px, 79.1% 33.6px, 87.46% 27.5px, 98.63% 30.8px, 100.09% 26.9px, 1.64% 33.4px, 1.37% 36.7px, 5.89% 31.4px, 5.89% 35.5px, 10.9% 22.5px, 10.65% 17.8px, 15.98% 33.9px, 15.93% 36.9px, 20.88% 36.8px, 20.7% 43.2px, 26.52% 24px, 26.31% 19.2px, 32.19% 31.3px, 32.01% 35.9px, 35.97% 36.2px, 35.86% 41.6px, 39.73% 31.5px, 39.67% 35.3px, 46.01% 36.9px, 45.86% 42.6px, 51.52% 33.5px, 51.55% 29.3px, 56.35% 28.1px, 56.34% 23.2px, 61.61% 32px, 61.52% 26.8px, 67.18% 18.4px, 67.2% 14.1px, 73.44% 39.9px, 73.56% 45.9px, 78.9% 42.9px, 79.12% 45.3px, 83.14% 27.3px, 83.13% 22.6px, 84.17% 29.1px, 84.2% 34.5px, 89.3% 28.2px, 89.54% 23.3px, 94.69% 37.5px, 94.94% 42.4px, 95.93% 33.8px, 96.03% 29.7px !important;
  filter: brightness(1) !important;
  transition: filter 0.9s ease !important;
}

#outer #main.dashboard > h2.heading:before,
#outer #main.dashboard .primary.header h2.heading:before {
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  bottom: -24px !important;
  height: 108px !important;
  z-index: 1 !important;
  margin: 0 !important;
  background-image: radial-gradient(circle 4.4px at left 1.64% bottom 44.3px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at left 6.13% bottom 45.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4px at 82.97% 49.3px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.1px at 56.31% 49.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.9px at left 35.92% bottom 40px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.7px at left 16.07% bottom 44.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at left 45.89% bottom 38.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 84.03% bottom 46.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.8px at left 78.99% bottom 36.3px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.3px at 61.46% 53.7px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.1px at left 20.84% bottom 38.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.2px at left 94.72% bottom 38.8px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4px at 10.84% 44.4px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4px at 26.42% 45.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4px at left 32.1% bottom 45.5px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.7px at left 51.54% bottom 52.4px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at 89.35% 49.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.7px at left 95.84% bottom 52px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.2px at left 39.72% bottom 45.9px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.3px at left 73.44% bottom 35.2px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.8px at 67.13% 40.4px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 0 !important;
  filter: drop-shadow(0 0 2px rgba(242, 185, 107, 0.9)) drop-shadow(0 0 7px rgba(242, 185, 107, 0.55)) drop-shadow(0 0 16px rgba(242, 185, 107, 0.3)) !important;
  transition: background-size 1s linear -0.5s !important;
}

#outer #main.dashboard > h2.heading:hover,
#outer #main.dashboard .primary.header h2.heading:hover {
  color: #FFF3DF !important;
  text-shadow: 0 0 14px rgba(242, 185, 107, 0.3) !important;
}

#outer #main.dashboard > h2.heading:hover:after,
#outer #main.dashboard .primary.header h2.heading:hover:after {
  filter: brightness(1.35) !important;
  transition: filter 1.4s ease 0.3s !important;
}

#outer #main.dashboard > h2.heading:hover:before,
#outer #main.dashboard .primary.header h2.heading:hover:before {
  background-size: 100% 899.8px, 100% 575.6px, 100% 532.4px, 100% 427px, 100% 254.5px, 100% 241.7px, 100% 194px, 100% 185.5px, 100% 131px, 100% 166.3px, 100% 104.8px, 100% 97.6px, 100% 104.2px, 100% 92.7px, 100% 87.6px, 100% 88.7px, 100% 78.8px, 100% 78px, 100% 64.7px, 100% 47.8px, 100% 49.3px !important;
  transition: background-size 1.8s ease-in -0.31s !important;
}

#outer #main.dashboard .primary.header h2.heading {
  flex-wrap: wrap !important;
  margin-bottom: 0.3em !important;
}

#outer #main.dashboard .primary.header h2.heading:after {
  flex: 0 0 100% !important;
}

#outer #main.dashboard.users-show > h2.heading:after,
#outer #main.dashboard.users-show .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 183.3% 202.4px at 53.28% -193px, transparent 99.38%, #555 99.68%, #555 100.32%, transparent 100.62%),
    radial-gradient(ellipse 191.3% 212.2px at 48.71% 213.2px, transparent 99.41%, #555 99.69%, #555 100.31%, transparent 100.59%),
    radial-gradient(ellipse 205.45% 129.6px at 55.7% -124px, transparent 99.04%, #555 99.5%, #555 100.5%, transparent 100.96%),
    radial-gradient(ellipse 179.88% 129.8px at 38.78% 130.8px, transparent 99.04%, #555 99.5%, #555 100.5%, transparent 100.96%),
    radial-gradient(ellipse 147.87% 140.4px at 50.24% -131.4px, transparent 99.11%, #555 99.54%, #555 100.46%, transparent 100.89%),
    radial-gradient(ellipse 141.82% 82.6px at 48.43% 83.6px, transparent 98.49%, #555 99.21%, #555 100.79%, transparent 101.51%),
    radial-gradient(ellipse 114.53% 64.4px at 42.04% -55.1px, transparent 98.06%, #555 98.99%, #555 101.01%, transparent 101.94%),
    radial-gradient(ellipse 118.8% 108.9px at 59.37% 109.9px, transparent 98.85%, #555 99.4%, #555 100.6%, transparent 101.15%),
    radial-gradient(ellipse 153.07% 130px at 52.12% -121.6px, transparent 99.04%, #555 99.5%, #555 100.5%, transparent 100.96%),
    radial-gradient(ellipse 159.41% 180.3px at 49.53% 181.3px, transparent 99.31%, #555 99.64%, #555 100.36%, transparent 100.69%),
    radial-gradient(ellipse 187.78% 147.5px at 59.69% -139.2px, transparent 99.15%, #555 99.56%, #555 100.44%, transparent 100.85%),
    radial-gradient(ellipse 205.95% 228.4px at 43.72% 229.4px, transparent 99.45%, #555 99.72%, #555 100.28%, transparent 100.55%),
    radial-gradient(ellipse 199.59% 153px at 54.97% -146.4px, transparent 99.18%, #555 99.58%, #555 100.42%, transparent 100.82%),
    radial-gradient(ellipse 3220.08% 197.7px at 721.68% 198.7px, transparent 99.37%, #555 99.67%, #555 100.33%, transparent 100.63%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 24.5%, #555 38.4%, #555 61.6%, transparent 75.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -9.6%, #555 22.9%, #555 77.1%, transparent 109.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 2.7%, #555 28.5%, #555 71.5%, transparent 97.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -49.5%, #555 4.8%, #555 95.2%, transparent 149.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -3.5%, #555 25.7%, #555 74.3%, transparent 103.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -56.7%, #555 1.5%, #555 98.5%, transparent 156.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 14%, #555 33.6%, #555 66.4%, transparent 86%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -12.4%, #555 21.6%, #555 78.4%, transparent 112.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 16.3%, #555 34.7%, #555 65.3%, transparent 83.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -25.7%, #555 15.6%, #555 84.4%, transparent 125.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 15.4%, #555 34.3%, #555 65.7%, transparent 84.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -8.6%, #555 23.3%, #555 76.7%, transparent 108.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 15.5%, #555 34.3%, #555 65.7%, transparent 84.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 4.5%, #555 29.3%, #555 70.7%, transparent 95.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -45.6%, #555 6.6%, #555 93.4%, transparent 145.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -52.8%, #555 3.3%, #555 96.7%, transparent 152.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -35.5%, #555 11.2%, #555 88.8%, transparent 135.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.2%, #555 33.3%, #555 66.7%, transparent 86.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 10.04% 10.4px, 10.08% 9.5px, 5.73% 6.6px, 6.56% 9.4px, 8.63% 10px, 5.3% 7.3px, 5.11% 10.3px, 8.33% 16px, 7.72% 9.4px, 10.28% 10.9px, 7.14% 9.3px, 10.08% 10.4px, 6.97% 7.6px, 0.56% 6.8px, 1px 6.8px, 5.8px 5.8px, 2.3px 6.1px, 4.7px 4.7px, 0.9px 5.4px, 5.5px 5.5px, 1px 3.4px, 6.1px 6.1px, 1.2px 4.2px, 5.5px 5.5px, 0.6px 3.2px, 4.9px 4.9px, 1px 5.5px, 5.9px 5.9px, 0.5px 3.1px, 4.7px 4.7px, 1.6px 6.2px, 5.3px 5.3px, 1px 3.5px, 5.7px 5.7px, 0.9px 3.6px, 4.6px 4.6px, 2px 3px, 5px 5px, 0.7px 5.8px, 5.8px 5.8px, 1.7px 5.7px, 4.4px 4.4px, 0.9px 6.7px, 5.5px 5.5px, 1px 4.7px, 6px 6px, 1.7px 5.1px, 4.3px 4.3px, 1.5px 2px, 6.2px 6.2px, 0.6px 3px, 5.9px 5.9px, 0.5px 6.5px, 4.4px 4.4px, 0.6px 5.4px, 5.2px 5.2px, 1.6px 4px, 4.6px 4.6px !important;
  background-position: -0.1% 25.7px, 10.86% 20.9px, 20.86% 28.4px, 26.99% 27.3px, 34.58% 34.7px, 42.29% 30.3px, 47.59% 31.4px, 54.65% 17.4px, 63.12% 23.6px, 73.32% 16.2px, 81.72% 25.1px, 92.13% 24.2px, 99.69% 32.7px, 100.09% 29.8px, 1.96% 31.9px, 1.78% 38.3px, 5.64% 35.1px, 5.71% 40.6px, 10.88% 26.1px, 10.79% 31.1px, 16.53% 19.6px, 16.33% 13.9px, 21.87% 29.4px, 21.65% 24.4px, 25.74% 30.2px, 25.59% 33px, 29.82% 25px, 29.64% 19.5px, 31.12% 30.6px, 31.1% 26.3px, 36.6% 43.5px, 36.43% 49.2px, 41.64% 31.9px, 41.56% 35px, 47.61% 37px, 47.52% 32.9px, 48.84% 38.7px, 49.03% 40.9px, 53.68% 13.7px, 53.76% 8.3px, 57.45% 15.7px, 57.59% 11.8px, 62.35% 32px, 62.32% 38.3px, 66.26% 19.8px, 66.34% 14.3px, 71.51% 12.3px, 71.44% 8.5px, 76.22% 27.1px, 76.11% 28.1px, 80.84% 30.2px, 81.06% 24.7px, 86.31% 25.5px, 86.48% 31.6px, 90.4% 27.9px, 90.51% 32.9px, 94.5% 33.3px, 94.76% 29.2px !important;
}

#outer #main.dashboard.users-show > h2.heading:before,
#outer #main.dashboard.users-show .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.9px at left 49.03% bottom 40.6px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at 66.26% 41.2px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.6px at left 86.33% bottom 50.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.1px at left 62.26% bottom 42.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.1px at 21.79% 51.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at left 5.9% bottom 41px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at left 47.53% bottom 48.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 36.5% bottom 32.1px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at 31.18% 52.6px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at 16.51% 41px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at left 2.04% bottom 42.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.7px at left 94.57% bottom 52.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.5px at left 75.97% bottom 52.8px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.5px at 71.35% 34.6px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4.4px at 29.75% 46.5px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 10.99% bottom 50.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.9px at left 25.7% bottom 48.6px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.3px at 53.74% 35.2px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.3px at left 41.6% bottom 46.1px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.4px at 80.89% 51.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.6px at 57.56% 38px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4px at left 90.32% bottom 48.5px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 100% !important;
}

#outer #main.dashboard.users-show > h2.heading:hover:before,
#outer #main.dashboard.users-show .primary.header h2.heading:hover:before {
  background-size: 100% 874.1px, 100% 581px, 100% 535.9px, 100% 342.7px, 100% 332.9px, 100% 242.7px, 100% 239.2px, 100% 146.9px, 100% 202.6px, 100% 139.5px, 100% 126.8px, 100% 133px, 100% 125.9px, 100% 75.7px, 100% 94.3px, 100% 92.4px, 100% 82.3px, 100% 57px, 100% 66.8px, 100% 72px, 100% 48.3px, 100% 59.7px !important;
}

#outer #main.dashboard.profile-show > h2.heading:after,
#outer #main.dashboard.profile-show .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 110.86% 118.7px at 46% -103.2px, transparent 98.95%, #555 99.45%, #555 100.55%, transparent 101.05%),
    radial-gradient(ellipse 102.85% 87.3px at 50.41% 88.3px, transparent 98.57%, #555 99.26%, #555 100.74%, transparent 101.43%),
    radial-gradient(ellipse 97.85% 70.6px at 47.44% -59.2px, transparent 98.23%, #555 99.08%, #555 100.92%, transparent 101.77%),
    radial-gradient(ellipse 88.55% 107.7px at 47.13% 108.7px, transparent 98.84%, #555 99.4%, #555 100.6%, transparent 101.16%),
    radial-gradient(ellipse 83.05% 68.4px at 50.03% -54.3px, transparent 98.17%, #555 99.05%, #555 100.95%, transparent 101.83%),
    radial-gradient(ellipse 83.56% 91.2px at 49.97% 92.2px, transparent 98.63%, #555 99.29%, #555 100.71%, transparent 101.37%),
    radial-gradient(ellipse 82.36% 51.8px at 50% -40.9px, transparent 97.59%, #555 98.75%, #555 101.25%, transparent 102.41%),
    radial-gradient(ellipse 84.04% 81.5px at 50.43% 82.5px, transparent 98.47%, #555 99.2%, #555 100.8%, transparent 101.53%),
    radial-gradient(ellipse 96.09% 65.3px at 56.97% -52.3px, transparent 98.09%, #555 99.01%, #555 100.99%, transparent 101.91%),
    radial-gradient(ellipse 106.19% 55.4px at 47.84% 56.4px, transparent 97.74%, #555 98.83%, #555 101.17%, transparent 102.26%),
    radial-gradient(ellipse 95.96% 53.8px at 47.19% -44.6px, transparent 97.68%, #555 98.79%, #555 101.21%, transparent 102.32%),
    radial-gradient(ellipse 116.92% 86.9px at 63.52% 87.9px, transparent 98.56%, #555 99.25%, #555 100.75%, transparent 101.44%),
    radial-gradient(ellipse 172.82% 172.9px at 52.93% -163.9px, transparent 99.28%, #555 99.62%, #555 100.38%, transparent 100.72%),
    radial-gradient(ellipse 517.85% 208.3px at 140.54% 209.3px, transparent 99.4%, #555 99.69%, #555 100.31%, transparent 100.6%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 19.4%, #555 36.1%, #555 63.9%, transparent 80.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 4.1%, #555 29.2%, #555 70.8%, transparent 95.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 32.5%, #555 42%, #555 58%, transparent 67.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -12%, #555 21.8%, #555 78.2%, transparent 112%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 0.7%, #555 27.6%, #555 72.4%, transparent 99.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 30.1%, #555 41%, #555 59%, transparent 69.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 2%, #555 28.2%, #555 71.8%, transparent 98%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 32%, #555 41.8%, #555 58.2%, transparent 68%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -27.6%, #555 14.7%, #555 85.3%, transparent 127.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 7.6%, #555 30.7%, #555 69.3%, transparent 92.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 19.2%, #555 36%, #555 64%, transparent 80.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 23.8%, #555 38.1%, #555 61.9%, transparent 76.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 27%, #555 39.5%, #555 60.5%, transparent 73%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 15.4%, #555 34.3%, #555 65.7%, transparent 84.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 5.7%, #555 29.8%, #555 70.2%, transparent 94.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 4.4%, #555 29.3%, #555 70.7%, transparent 95.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -18.6%, #555 18.8%, #555 81.2%, transparent 118.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 9.73% 16.5px, 7.72% 12.7px, 6.56% 12.4px, 11.06% 22.6px, 7.49% 15.1px, 9.92% 19.4px, 5.72% 11.9px, 8.81% 17.6px, 6.18% 14px, 4.75% 8.6px, 5.1% 10.2px, 6.76% 15.3px, 9.1% 10px, 3.66% 10px, 1px 2.8px, 6.1px 6.1px, 1px 6.4px, 6.2px 6.2px, 2px 4.2px, 5px 5px, 1.2px 6.7px, 4.4px 4.4px, 3.9px 5.2px, 4.7px 4.7px, 0.9px 2.7px, 5.7px 5.7px, 1.1px 6.3px, 4.3px 4.3px, 3.1px 6.3px, 4.3px 4.3px, 1.2px 6.1px, 5px 5px, 4px 4.7px, 4.6px 4.6px, 0.7px 6.8px, 5px 5px, 1.5px 2.4px, 4.7px 4.7px, 2.8px 2.3px, 5.4px 5.4px, 2.5px 4px, 5.4px 5.4px, 2.7px 5px, 5.4px 5.4px, 1.7px 5.9px, 5.6px 5.6px, 1.3px 3.2px, 6.1px 6.1px, 1.4px 2.2px, 5.1px 5.1px, 1px 5.9px, 6.1px 6.1px, 0.8px 6.7px, 6.2px 6.2px !important;
  background-position: -0.1% 27.2px, 10.25% 16.6px, 18.19% 24.8px, 26.28% 8.8px, 37.02% 29.4px, 46.13% 12.1px, 54.4% 29.5px, 62.32% 13.9px, 69.78% 28.9px, 75.02% 29px, 80.11% 33.8px, 86.81% 20.5px, 96.28% 24.5px, 100.09% 18.7px, 2.58% 38.3px, 2.31% 32.7px, 7.6% 37.2px, 7.4% 43.2px, 13.85% 17.9px, 13.57% 21.5px, 17.76% 24.5px, 17.75% 20.5px, 22.62% 24px, 22.31% 20.1px, 28.97% 9.9px, 29% 12.1px, 33.49% 17.8px, 33.53% 14px, 38.81% 36.4px, 38.59% 32.7px, 45.2% 8.1px, 45.09% 3.5px, 49.77% 14.9px, 50.07% 11.2px, 55.21% 32.4px, 55.29% 27.8px, 59.58% 14.6px, 59.44% 10.6px, 65.62% 26.8px, 65.95% 22.7px, 71.71% 35.5px, 71.99% 38.8px, 77.83% 37.3px, 78.13% 32.7px, 78.68% 42.9px, 78.65% 48.4px, 84.9% 18.4px, 84.9% 12.9px, 88.94% 29.4px, 88.9% 31px, 94.19% 26.4px, 94.35% 20.7px, 99.08% 21.6px, 99.39% 27.9px !important;
}

#outer #main.dashboard.profile-show > h2.heading:before,
#outer #main.dashboard.profile-show .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.5px at left 99.11% bottom 53px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4.5px at left 7.64% bottom 37.7px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.8px at 22.43% 46.4px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at 84.71% 40px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.4px at 94.11% 47.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.1px at left 77.99% bottom 48.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.7px at 50.07% 37.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at 65.87% 49.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.9px at 45.11% 30px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.2px at left 78.5% bottom 32.8px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.5px at 33.59% 40.1px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.6px at 17.88% 46.7px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at left 88.72% bottom 50.5px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.9px at left 55.26% bottom 53.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at left 71.88% bottom 42.5px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at 59.4% 36.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.3px at 29.11% 39px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at 13.74% 48px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at left 2.57% bottom 48.3px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.5px at left 38.64% bottom 49.2px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100% !important;
}

#outer #main.dashboard.profile-show > h2.heading:hover:before,
#outer #main.dashboard.profile-show .primary.header h2.heading:hover:before {
  background-size: 100% 999px, 100% 468.6px, 100% 440.7px, 100% 354px, 100% 321.5px, 100% 246.7px, 100% 182.9px, 100% 181.5px, 100% 104.9px, 100% 102.9px, 100% 101.5px, 100% 114.4px, 100% 109.7px, 100% 100.6px, 100% 75.9px, 100% 62.9px, 100% 61.1px, 100% 66.6px, 100% 61.6px, 100% 57.3px !important;
}

#outer #main.dashboard.pseuds-index > h2.heading:after,
#outer #main.dashboard.pseuds-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 91.7% 49.6px at 49.12% -40.9px, transparent 97.48%, #555 98.69%, #555 101.31%, transparent 102.52%),
    radial-gradient(ellipse 88.76% 95px at 48.39% 96px, transparent 98.68%, #555 99.32%, #555 100.68%, transparent 101.32%),
    radial-gradient(ellipse 84.26% 71.4px at 49.29% -56.8px, transparent 98.25%, #555 99.09%, #555 100.91%, transparent 101.75%),
    radial-gradient(ellipse 86.22% 59.6px at 52.12% 60.6px, transparent 97.9%, #555 98.91%, #555 101.09%, transparent 102.1%),
    radial-gradient(ellipse 86.03% 55.5px at 47.88% -43.9px, transparent 97.75%, #555 98.83%, #555 101.17%, transparent 102.25%),
    radial-gradient(ellipse 82.99% 68.2px at 50% 69.2px, transparent 98.17%, #555 99.05%, #555 100.95%, transparent 101.83%),
    radial-gradient(ellipse 89.41% 46.6px at 54.47% -36.7px, transparent 97.32%, #555 98.61%, #555 101.39%, transparent 102.68%),
    radial-gradient(ellipse 106.09% 71.2px at 53.24% 72.2px, transparent 98.24%, #555 99.09%, #555 100.91%, transparent 101.76%),
    radial-gradient(ellipse 107.09% 89.1px at 46.9% -77px, transparent 98.6%, #555 99.27%, #555 100.73%, transparent 101.4%),
    radial-gradient(ellipse 101.19% 79px at 50.32% 80px, transparent 98.42%, #555 99.18%, #555 100.82%, transparent 101.58%),
    radial-gradient(ellipse 121.74% 115.5px at 59.28% -100.4px, transparent 98.92%, #555 99.44%, #555 100.56%, transparent 101.08%),
    radial-gradient(ellipse 162.27% 171.8px at 53.82% 172.8px, transparent 99.27%, #555 99.62%, #555 100.38%, transparent 100.73%),
    radial-gradient(ellipse 187.52% 214.8px at 53.15% -205.3px, transparent 99.42%, #555 99.7%, #555 100.3%, transparent 100.58%),
    radial-gradient(ellipse 260.03% 183.1px at 65.18% 184.1px, transparent 99.32%, #555 99.64%, #555 100.36%, transparent 100.68%),
    linear-gradient(to bottom right, transparent 27.6%, #555 39.8%, #555 60.2%, transparent 72.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 24.8%, #555 38.5%, #555 61.5%, transparent 75.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 17.8%, #555 35.4%, #555 64.6%, transparent 82.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -40.6%, #555 8.8%, #555 91.2%, transparent 140.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 12.2%, #555 32.8%, #555 67.2%, transparent 87.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 4.8%, #555 29.4%, #555 70.6%, transparent 95.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 5.6%, #555 29.8%, #555 70.2%, transparent 94.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -1%, #555 26.8%, #555 73.2%, transparent 101%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -3.9%, #555 25.5%, #555 74.5%, transparent 103.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -30.5%, #555 13.4%, #555 86.6%, transparent 130.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -31.2%, #555 13.1%, #555 86.9%, transparent 131.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 11.9%, #555 32.7%, #555 67.3%, transparent 88.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.6%, #555 33.5%, #555 66.5%, transparent 86.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 21.1%, #555 36.8%, #555 63.2%, transparent 78.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 30.8%, #555 41.3%, #555 58.7%, transparent 69.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 0.8%, #555 27.6%, #555 72.4%, transparent 99.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 25.3%, #555 38.8%, #555 61.2%, transparent 74.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 20%, #555 36.4%, #555 63.6%, transparent 80%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 4.92% 9.7px, 9.73% 19px, 7.7% 15.6px, 6.29% 13.4px, 5.87% 12.6px, 7.47% 15px, 4.74% 10.9px, 6.1% 11px, 7.57% 13.2px, 7.1% 11.9px, 8.63% 16.1px, 9.63% 11.4px, 10.41% 10.5px, 6.4% 11.2px, 2.9px 4.6px, 4.9px 4.9px, 2.5px 4.7px, 6px 6px, 2.2px 2.7px, 5.2px 5.2px, 0.6px 5.6px, 5.6px 5.6px, 1.6px 4.1px, 5.7px 5.7px, 1.2px 5.3px, 4.6px 4.6px, 1.3px 5px, 4.6px 4.6px, 1.2px 2.6px, 6.1px 6.1px, 1px 3.5px, 4.4px 4.4px, 1.1px 2.6px, 4.8px 4.8px, 0.7px 6.6px, 4.5px 4.5px, 0.7px 6.3px, 4.8px 4.8px, 1.5px 5.4px, 4.9px 4.9px, 1px 6.1px, 6.1px 6.1px, 1.6px 4.6px, 4.3px 4.3px, 2px 5.6px, 4.5px 4.5px, 3.3px 6.1px, 6.1px 6.1px, 1.2px 3.4px, 4.6px 4.6px, 2.4px 5.4px, 5.6px 5.6px, 1.9px 6.2px, 5.4px 5.4px !important;
  background-position: -0.1% 31.1px, 5.14% 16.3px, 15.38% 32.5px, 23.17% 21.1px, 29.55% 28.6px, 36.21% 15.6px, 42.82% 28.6px, 48.29% 22.6px, 55.46% 26.7px, 63.13% 16.8px, 71.76% 26.5px, 81.9% 24.8px, 93.16% 31.7px, 100.1% 28px, 0.94% 32.7px, 1.08% 28.5px, 6.76% 21.8px, 6.85% 25.7px, 12.59% 21.5px, 12.71% 17.2px, 18.75% 46.6px, 18.56% 51.8px, 24.37% 18.3px, 24.12% 13.2px, 30.77% 40.2px, 30.81% 45px, 35.46% 19.6px, 35.52% 24.1px, 36.53% 14.4px, 36.31% 9px, 42.32% 33.6px, 42.27% 29.6px, 46.21% 25.7px, 46.08% 21.5px, 50.41% 19.7px, 50.46% 15.6px, 55.17% 38.8px, 55.24% 44.7px, 61.14% 13.2px, 61.05% 8.8px, 64.86% 17.2px, 64.92% 11.5px, 70.3% 41.5px, 70.23% 45.6px, 76.85% 28px, 77.06% 33.2px, 81.34% 27.5px, 81.15% 32.9px, 85.66% 38px, 85.66% 40.9px, 91.34% 39.9px, 91.66% 44.6px, 96.85% 29.4px, 96.85% 35.1px !important;
}

#outer #main.dashboard.pseuds-index > h2.heading:before,
#outer #main.dashboard.pseuds-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.6px at left 76.95% bottom 48.6px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4px at 12.89% 43.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.1px at left 96.62% bottom 46.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.7px at left 85.51% bottom 40.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at 64.84% 38.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 91.45% bottom 36.6px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.7px at left 30.89% bottom 36.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at 7.08% 52.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 18.72% bottom 29.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at left 70.15% bottom 36.3px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.8px at left 1.3% bottom 53px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at 50.46% 41.9px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.7px at 35.58% 50.4px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at 36.39% 36px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.8px at 46.09% 47.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.2px at 24.26% 40px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.8px at left 55.22% bottom 36.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.8px at 61% 35.3px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at left 80.98% bottom 48px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.6px at left 42.31% bottom 52.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100% !important;
}

#outer #main.dashboard.pseuds-index > h2.heading:hover:before,
#outer #main.dashboard.pseuds-index .primary.header h2.heading:hover:before {
  background-size: 100% 960.6px, 100% 577.7px, 100% 525.5px, 100% 331.5px, 100% 254.3px, 100% 194.5px, 100% 170.9px, 100% 194.3px, 100% 101.3px, 100% 105.6px, 100% 140px, 100% 96.3px, 100% 106.2px, 100% 74.8px, 100% 87.1px, 100% 65.2px, 100% 56.1px, 100% 49.1px, 100% 60.9px, 100% 61.5px !important;
}

#outer #main.dashboard.preferences-index > h2.heading:after,
#outer #main.dashboard.preferences-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 137.19% 111.4px at 38.39% -99.1px, transparent 98.88%, #555 99.42%, #555 100.58%, transparent 101.12%),
    radial-gradient(ellipse 98.09% 66.8px at 44.64% 67.8px, transparent 98.13%, #555 99.03%, #555 100.97%, transparent 101.87%),
    radial-gradient(ellipse 92.3% 74.1px at 51.96% -61px, transparent 98.31%, #555 99.12%, #555 100.88%, transparent 101.69%),
    radial-gradient(ellipse 88.74% 62.4px at 46.42% 63.4px, transparent 98%, #555 98.96%, #555 101.04%, transparent 102%),
    radial-gradient(ellipse 82.41% 52.8px at 50% -41.7px, transparent 97.63%, #555 98.77%, #555 101.23%, transparent 102.37%),
    radial-gradient(ellipse 82.74% 60.6px at 50% 61.6px, transparent 97.94%, #555 98.93%, #555 101.07%, transparent 102.06%),
    radial-gradient(ellipse 83.08% 71.2px at 50% -56.6px, transparent 98.25%, #555 99.09%, #555 100.91%, transparent 101.75%),
    radial-gradient(ellipse 85.49% 82.8px at 51.28% 83.8px, transparent 98.49%, #555 99.21%, #555 100.79%, transparent 101.51%),
    radial-gradient(ellipse 93.73% 58.6px at 53.88% -47.7px, transparent 97.87%, #555 98.89%, #555 101.11%, transparent 102.13%),
    radial-gradient(ellipse 109.22% 113px at 52.85% 114px, transparent 98.89%, #555 99.42%, #555 100.58%, transparent 101.11%),
    radial-gradient(ellipse 133.31% 161.6px at 57.2% -145.5px, transparent 99.23%, #555 99.6%, #555 100.4%, transparent 100.77%),
    radial-gradient(ellipse 164.16% 197px at 52.53% 198px, transparent 99.37%, #555 99.67%, #555 100.33%, transparent 100.63%),
    radial-gradient(ellipse 151.18% 149.5px at 43.96% -127.2px, transparent 99.16%, #555 99.57%, #555 100.43%, transparent 100.84%),
    linear-gradient(to bottom left, transparent 22%, #555 37.3%, #555 62.7%, transparent 78%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 25.4%, #555 38.8%, #555 61.2%, transparent 74.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 6.4%, #555 30.2%, #555 69.8%, transparent 93.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 10.5%, #555 32%, #555 68%, transparent 89.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 28.3%, #555 40.1%, #555 59.9%, transparent 71.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -11.3%, #555 22.2%, #555 77.8%, transparent 111.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 5.4%, #555 29.7%, #555 70.3%, transparent 94.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 26.9%, #555 39.5%, #555 60.5%, transparent 73.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 31.4%, #555 41.5%, #555 58.5%, transparent 68.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 5.8%, #555 29.9%, #555 70.1%, transparent 94.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 12.6%, #555 33%, #555 67%, transparent 87.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 28.7%, #555 40.3%, #555 59.7%, transparent 71.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -35.7%, #555 11%, #555 89%, transparent 135.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -3.2%, #555 25.8%, #555 74.2%, transparent 103.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -56.2%, #555 1.7%, #555 98.3%, transparent 156.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 7.38% 13.4px, 6.19% 13px, 7.3% 14.2px, 6.4% 13.9px, 5.82% 12.1px, 6.65% 13.6px, 7.8% 15.6px, 8.81% 17.8px, 5.69% 12px, 9.4% 15.6px, 11.02% 17.2px, 10.91% 12px, 8.99% 23.2px, 2.1px 5.8px, 5.2px 5.2px, 2.7px 4.1px, 5.6px 5.6px, 1.3px 5.7px, 6.2px 6.2px, 1.4px 5.2px, 4.6px 4.6px, 1px 4.4px, 5.3px 5.3px, 1px 3.1px, 6.1px 6.1px, 1px 2.6px, 4.8px 4.8px, 2.8px 6.3px, 6px 6px, 1px 5px, 5.1px 5.1px, 1px 2.5px, 4.4px 4.4px, 1.3px 4.1px, 6.2px 6.2px, 2.7px 5.3px, 5.4px 5.4px, 3.6px 5.3px, 6.1px 6.1px, 1.3px 5px, 4.6px 4.6px, 1.6px 4.3px, 4.6px 4.6px, 2.9px 6.1px, 6.1px 6.1px, 0.6px 5.9px, 4.5px 4.5px, 1.1px 3.1px, 4.7px 4.7px, 1px 2.6px, 5.4px 5.4px, 1px 3.9px, 5.7px 5.7px, 0.5px 3.8px, 5.1px 5.1px !important;
  background-position: -0.1% 17.3px, 7.58% 10.5px, 14.16% 21.5px, 21.63% 14.8px, 28.1% 26.7px, 34.39% 15.2px, 41.83% 26.7px, 50.65% 10.9px, 58.12% 25px, 66.58% 14.4px, 78.15% 25px, 90.22% 21.9px, 100.1% 14.9px, 2.48% 23.9px, 2.18% 19.2px, 7.69% 10.9px, 7.34% 6.2px, 13.72% 26.4px, 13.44% 31.6px, 19.12% 25px, 18.91% 20.9px, 22.86% 11.5px, 22.75% 6.5px, 28.45% 36.8px, 28.4% 39.5px, 29.46% 35.2px, 29.39% 30.8px, 35.82% 9.9px, 36% 4.5px, 41.36% 35.2px, 41.37% 30.5px, 47.4% 17.5px, 47.29% 13.6px, 48.52% 15.6px, 48.65% 19.3px, 53.36% 17.7px, 53.16% 22.4px, 59.53% 27.3px, 59.25% 22px, 64.29% 16px, 64.43% 20.5px, 65.22% 11px, 65.13% 7px, 71.06% 32.6px, 70.89% 38px, 77.13% 34.7px, 77.27% 30.6px, 81.68% 29.2px, 81.89% 31.8px, 85.45% 20.4px, 85.63% 15.4px, 90.12% 23.9px, 90.32% 18.6px, 95.58% 33.2px, 95.72% 28.5px !important;
}

#outer #main.dashboard.preferences-index > h2.heading:before,
#outer #main.dashboard.preferences-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.5px at 48.66% 46.3px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.6px at left 77.16% bottom 51.1px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4px at 2.41% 45.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.1px at 85.45% 42.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.5px at left 28.52% bottom 41.4px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.9px at left 41.41% bottom 50.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at 53.14% 49.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at left 81.75% bottom 49.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at 65.07% 33.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at 36.07% 31.5px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at 7.56% 33px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.8px at left 29.48% bottom 50.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.1px at 22.88% 33.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.5px at left 70.77% bottom 42.9px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4.5px at left 13.65% bottom 49.3px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.7px at 64.37% 46.8px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.5px at 59.2% 49.1px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.7px at 19.04% 47.2px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.6px at 47.3% 39.8px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.2px at 90.11% 45.5px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4px at left 95.51% bottom 52.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100% !important;
}

#outer #main.dashboard.preferences-index > h2.heading:hover:before,
#outer #main.dashboard.preferences-index .primary.header h2.heading:hover:before {
  background-size: 100% 990.7px, 100% 622.6px, 100% 466.3px, 100% 379.2px, 100% 268.3px, 100% 298.4px, 100% 236.3px, 100% 214px, 100% 114.6px, 100% 104.7px, 100% 98.2px, 100% 132.1px, 100% 76.7px, 100% 91.9px, 100% 91.3px, 100% 80.6px, 100% 80.3px, 100% 69.5px, 100% 56.3px, 100% 58.8px, 100% 65.1px !important;
}

#outer #main.dashboard.skins-index > h2.heading:after,
#outer #main.dashboard.skins-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 133.47% 147.1px at 48.63% 148.1px, transparent 99.15%, #555 99.56%, #555 100.44%, transparent 100.85%),
    radial-gradient(ellipse 114.6% 88.6px at 44.62% -77.1px, transparent 98.59%, #555 99.27%, #555 100.73%, transparent 101.41%),
    radial-gradient(ellipse 94.29% 50.7px at 46.36% 51.7px, transparent 97.53%, #555 98.72%, #555 101.28%, transparent 102.47%),
    radial-gradient(ellipse 85.74% 68.2px at 48.34% -54.2px, transparent 98.17%, #555 99.05%, #555 100.95%, transparent 101.83%),
    radial-gradient(ellipse 82.82% 62.8px at 50% 63.8px, transparent 98.01%, #555 98.96%, #555 101.04%, transparent 101.99%),
    radial-gradient(ellipse 84.42% 94.1px at 50.52% -75.1px, transparent 98.67%, #555 99.31%, #555 100.69%, transparent 101.33%),
    radial-gradient(ellipse 87.01% 46.7px at 51.94% 47.7px, transparent 97.32%, #555 98.61%, #555 101.39%, transparent 102.68%),
    radial-gradient(ellipse 89.08% 76.8px at 48.46% -62.3px, transparent 98.37%, #555 99.15%, #555 100.85%, transparent 101.63%),
    radial-gradient(ellipse 88.27% 97.4px at 50.82% 98.4px, transparent 98.72%, #555 99.33%, #555 100.67%, transparent 101.28%),
    radial-gradient(ellipse 85.98% 70.2px at 48.24% -55.8px, transparent 98.22%, #555 99.07%, #555 100.93%, transparent 101.78%),
    radial-gradient(ellipse 83.81% 97.2px at 50.13% 98.2px, transparent 98.71%, #555 99.33%, #555 100.67%, transparent 101.29%),
    radial-gradient(ellipse 84.23% 67.6px at 50.5% -53.8px, transparent 98.15%, #555 99.04%, #555 100.96%, transparent 101.85%),
    radial-gradient(ellipse 93.58% 84.2px at 54.72% 85.2px, transparent 98.51%, #555 99.23%, #555 100.77%, transparent 101.49%),
    linear-gradient(to bottom left, transparent 27.1%, #555 39.6%, #555 60.4%, transparent 72.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -44.7%, #555 7%, #555 93%, transparent 144.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 9%, #555 31.4%, #555 68.6%, transparent 91%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -18.3%, #555 18.9%, #555 81.1%, transparent 118.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -1.5%, #555 26.6%, #555 73.4%, transparent 101.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 20.7%, #555 36.7%, #555 63.3%, transparent 79.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 14.6%, #555 33.9%, #555 66.1%, transparent 85.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -31.1%, #555 13.1%, #555 86.9%, transparent 131.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -19.9%, #555 18.2%, #555 81.8%, transparent 119.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -13.2%, #555 21.3%, #555 78.7%, transparent 113.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 30.8%, #555 41.3%, #555 58.7%, transparent 69.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 12.6%, #555 33%, #555 67%, transparent 87.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 15.1%, #555 34.2%, #555 65.8%, transparent 84.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 32.4%, #555 42%, #555 58%, transparent 67.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 16.3%, #555 34.7%, #555 65.3%, transparent 83.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 7.2%, #555 30.5%, #555 69.5%, transparent 92.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 19.9%, #555 36.3%, #555 63.7%, transparent 80.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 10.02% 12.9px, 7.03% 12.5px, 4.88% 10.3px, 7.23% 15px, 6.89% 14px, 10.13% 20px, 4.88% 10.5px, 7.84% 15.5px, 10.03% 19.1px, 7.42% 15.4px, 10.54% 20.6px, 7.29% 14.8px, 8.18% 18.1px, 2.7px 5.2px, 5.2px 5.2px, 1px 3.2px, 4.4px 4.4px, 0.6px 2.6px, 5px 5px, 1.8px 2px, 6.1px 6.1px, 0.8px 3.6px, 5px 5px, 1.1px 4.1px, 4.2px 4.2px, 2px 6.3px, 4.4px 4.4px, 1.7px 4.1px, 4.6px 4.6px, 0.7px 3.1px, 6px 6px, 0.8px 3.8px, 5.5px 5.5px, 0.9px 2.5px, 5.4px 5.4px, 3.6px 4.7px, 5.8px 5.8px, 1.6px 3.4px, 4.9px 4.9px, 1.8px 3.3px, 5.3px 5.3px, 1px 5.6px, 4.3px 4.3px, 4.4px 4.4px, 4.8px 4.8px, 1.7px 4.6px, 5.9px 5.9px, 1.3px 5.5px, 5.2px 5.2px, 2.8px 2.4px, 5.7px 5.7px, 1px 4.4px, 5.8px 5.8px !important;
  background-position: -0.1% 22.7px, 10.48% 29.7px, 17.44% 23.7px, 22.95% 30.2px, 30.44% 18.2px, 39% 30.2px, 47.31% 22.5px, 53.92% 27.9px, 63.75% 10.8px, 72.59% 24.7px, 83.21% 6.1px, 91.47% 24.5px, 100.1% 9.9px, 1.24% 28.9px, 1.35% 33.5px, 5.51% 23.9px, 5.37% 26.7px, 10.14% 33.3px, 10.05% 28.8px, 16.06% 34.1px, 16.17% 35.1px, 21.42% 29.6px, 21.39% 25px, 25.63% 43.6px, 25.65% 47.2px, 31.37% 13.1px, 31.47% 9.1px, 36.12% 38.5px, 35.94% 42.1px, 47.16% 23.7px, 47.07% 26.3px, 52% 36.7px, 52.09% 31.7px, 52.9% 42.1px, 52.8% 44px, 58.76% 21.7px, 59.08% 25.4px, 63.23% 12.3px, 63.12% 15.1px, 68.09% 32.8px, 67.96% 35.4px, 69.09% 31px, 69.14% 27.1px, 75.23% 22.7px, 75.57% 26.2px, 83.38% 16px, 83.35% 20px, 88.25% 32.7px, 88.5% 28px, 93.07% 20.5px, 93.49% 21.7px, 97.32% 7.1px, 97.5% 1.7px !important;
}

#outer #main.dashboard.skins-index > h2.heading:before,
#outer #main.dashboard.skins-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.1px at left 52.78% bottom 37.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.1px at left 52.08% bottom 49.6px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.5px at 69.06% 53.2px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4.3px at 93.26% 48.5px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.6px at 31.54% 35.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.3px at 59.04% 52.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.4px at left 16.35% bottom 45.8px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.7px at left 36% bottom 39.6px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 67.87% bottom 45.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.9px at 63.06% 41.6px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4px at left 1.58% bottom 47.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.9px at left 10.23% bottom 52.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at 83.17% 47px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.5px at left 25.75% bottom 34.7px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4.4px at 47.08% 53.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.8px at 75.45% 52.6px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4px at left 88.32% bottom 53.4px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.6px at 5.55% 53px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.3px at 97.26% 28.6px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at 21.52% 51.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 0 !important;
}

#outer #main.dashboard.skins-index > h2.heading:hover:before,
#outer #main.dashboard.skins-index .primary.header h2.heading:hover:before {
  background-size: 100% 697.8px, 100% 754.8px, 100% 555.8px, 100% 393.6px, 100% 251.8px, 100% 288.9px, 100% 205.1px, 100% 162.6px, 100% 157.2px, 100% 130.6px, 100% 132.3px, 100% 124.5px, 100% 98.1px, 100% 71.1px, 100% 94.6px, 100% 82.8px, 100% 77.9px, 100% 74.6px, 100% 38.8px, 100% 63.6px !important;
}

#outer #main.dashboard.works-index > h2.heading:after,
#outer #main.dashboard.works-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 233.8% 230.3px at 50.38% 231.3px, transparent 99.46%, #555 99.72%, #555 100.28%, transparent 100.54%),
    radial-gradient(ellipse 180.38% 208.2px at 38.37% -195.1px, transparent 99.4%, #555 99.69%, #555 100.31%, transparent 100.6%),
    radial-gradient(ellipse 130.67% 69.4px at 45.9% 70.4px, transparent 98.2%, #555 99.06%, #555 100.94%, transparent 101.8%),
    radial-gradient(ellipse 131.4% 137.5px at 53.46% -125.1px, transparent 99.09%, #555 99.53%, #555 100.47%, transparent 100.91%),
    radial-gradient(ellipse 133.61% 121.4px at 47.45% 122.4px, transparent 98.97%, #555 99.46%, #555 100.54%, transparent 101.03%),
    radial-gradient(ellipse 165.79% 196.3px at 64.69% -180.2px, transparent 99.36%, #555 99.67%, #555 100.33%, transparent 100.64%),
    radial-gradient(ellipse 233.62% 163.7px at 50% 164.7px, transparent 99.24%, #555 99.6%, #555 100.4%, transparent 100.76%),
    radial-gradient(ellipse 200.25% 174.1px at 42.78% -166.1px, transparent 99.28%, #555 99.63%, #555 100.37%, transparent 100.72%),
    radial-gradient(ellipse 200.41% 180.3px at 57.22% 181.3px, transparent 99.31%, #555 99.64%, #555 100.36%, transparent 100.69%),
    radial-gradient(ellipse 218.87% 181.1px at 46.71% -174.9px, transparent 99.31%, #555 99.64%, #555 100.36%, transparent 100.69%),
    radial-gradient(ellipse 219.83% 220.7px at 53.3% 221.7px, transparent 99.43%, #555 99.71%, #555 100.29%, transparent 100.57%),
    radial-gradient(ellipse 235.73% 238.3px at 50% -232.1px, transparent 99.48%, #555 99.73%, #555 100.27%, transparent 100.52%),
    radial-gradient(ellipse 1243.43% 172.4px at 265.73% 173.4px, transparent 99.28%, #555 99.62%, #555 100.38%, transparent 100.72%),
    linear-gradient(to bottom left, transparent 10.9%, #555 32.2%, #555 67.8%, transparent 89.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -1.9%, #555 26.4%, #555 73.6%, transparent 101.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 6%, #555 30%, #555 70%, transparent 94%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 14.4%, #555 33.8%, #555 66.2%, transparent 85.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 8.9%, #555 31.3%, #555 68.7%, transparent 91.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -5.8%, #555 24.6%, #555 75.4%, transparent 105.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 25.5%, #555 38.9%, #555 61.1%, transparent 74.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 14%, #555 33.7%, #555 66.3%, transparent 86%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -8.7%, #555 23.3%, #555 76.7%, transparent 108.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -23.6%, #555 16.5%, #555 83.5%, transparent 123.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -13.4%, #555 21.2%, #555 78.8%, transparent 113.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -48.3%, #555 5.3%, #555 94.7%, transparent 148.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -1.2%, #555 26.7%, #555 73.3%, transparent 101.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -49.2%, #555 4.9%, #555 95.1%, transparent 149.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 27.1%, #555 39.6%, #555 60.4%, transparent 72.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -46.7%, #555 6%, #555 94%, transparent 146.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 8.96% 7.2px, 10.49% 14.2px, 4.83% 7.8px, 9.51% 13.5px, 8.26% 11.4px, 10.76% 17.1px, 6.37% 5.6px, 7.9% 9px, 8.18% 9.2px, 7.52% 7.2px, 9.13% 8.3px, 9.19% 7.2px, 1.26% 5.8px, 1.5px 3.8px, 5.5px 5.5px, 1.1px 2.9px, 4.3px 4.3px, 1.3px 4.8px, 4.9px 4.9px, 1px 6.9px, 5.9px 5.9px, 1.6px 4.9px, 4.9px 4.9px, 1.4px 3.9px, 5.4px 5.4px, 1px 4px, 5.3px 5.3px, 2.4px 5.8px, 5.9px 5.9px, 1.6px 6.5px, 5.7px 5.7px, 1px 5px, 4.2px 4.2px, 1px 3.5px, 6px 6px, 1px 5.7px, 4.3px 4.3px, 0.8px 4.1px, 5px 5px, 0.9px 2.3px, 5.3px 5.3px, 0.6px 4.6px, 4.4px 4.4px, 1.1px 4.8px, 5.8px 5.8px, 1px 6.1px, 4.4px 4.4px, 1px 3.1px, 6px 6px, 0.6px 4.7px, 4.7px 4.7px, 1px 3.5px, 4.4px 4.4px, 2.6px 6.1px, 4.3px 4.3px, 1px 4.8px, 5.6px 5.6px, 0.6px 2.5px, 6.1px 6.1px !important;
  background-position: -0.1% 26.6px, 9.7% 24px, 19.96% 20px, 26.13% 25.7px, 35.94% 21.1px, 46% 30.5px, 55.14% 37.8px, 62.78% 38.2px, 71.38% 31px, 79.52% 33.7px, 89% 27.3px, 98.91% 32.1px, 100.09% 28.4px, 2.36% 24.8px, 2.04% 19.8px, 7.02% 26.5px, 7.01% 22.7px, 11.22% 31.8px, 11.2% 27.3px, 12.36% 37.2px, 12.2% 43.6px, 13.27% 37.1px, 13.03% 41.5px, 17.26% 26.9px, 17.01% 22px, 23.01% 24.1px, 22.81% 27.6px, 28.25% 38.2px, 27.98% 43.4px, 33.63% 20.7px, 33.45% 15.5px, 38.47% 23.4px, 38.43% 28px, 43.16% 35.7px, 43.16% 30.1px, 47.56% 46.5px, 47.62% 51.8px, 52.76% 36.2px, 52.7% 31.6px, 57.67% 39.4px, 57.82% 34.6px, 63.96% 43.4px, 63.96% 47.6px, 69.81% 32px, 69.79% 36.4px, 75.1% 32.4px, 75.2% 28.5px, 79.29% 38.2px, 79.4% 40.9px, 83.99% 24.5px, 84.17% 20.2px, 85% 28.5px, 85.15% 31.6px, 89.34% 25.4px, 89.59% 21.6px, 90.2% 29px, 90.34% 23.8px, 95.64% 38px, 95.79% 40px !important;
}

#outer #main.dashboard.works-index > h2.heading:before,
#outer #main.dashboard.works-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.6px at left 85.01% bottom 50.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.2px at 90.13% 50.6px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.3px at left 12.4% bottom 37.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at 11.38% 53.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.9px at left 13.19% bottom 40.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at left 28.1% bottom 37.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.5px at left 38.48% bottom 53.9px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.6px at left 47.63% bottom 30.1px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.6px at left 75.1% bottom 53.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.4px at left 79.24% bottom 40.1px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.6px at left 63.91% bottom 34.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.1px at left 22.94% bottom 53.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.4px at left 95.54% bottom 40.9px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at left 69.69% bottom 44.7px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.1px at 17.17% 48.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.2px at 2.28% 46.6px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at 89.43% 47.8px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.2px at 33.53% 42.4px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at 7.18% 48.9px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.4px at left 43.19% bottom 50.9px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.8px at 84.02% 46.6px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.9px at left 52.69% bottom 49.9px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at left 57.78% bottom 46.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100% !important;
}

#outer #main.dashboard.works-index > h2.heading:hover:before,
#outer #main.dashboard.works-index .primary.header h2.heading:hover:before {
  background-size: 100% 915.7px, 100% 655.2px, 100% 426.1px, 100% 460.1px, 100% 272.8px, 100% 232.1px, 100% 284.5px, 100% 134.6px, 100% 212px, 100% 137.5px, 100% 105.2px, 100% 148.9px, 100% 102.6px, 100% 102.9px, 100% 100.4px, 100% 90px, 100% 85.8px, 100% 72.9px, 100% 76.3px, 100% 75.8px, 100% 65.2px, 100% 62.3px, 100% 55.9px !important;
}

#outer #main.dashboard.works-drafts > h2.heading:after,
#outer #main.dashboard.works-drafts .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 97.37% 95.8px at 54.37% 96.8px, transparent 98.7%, #555 99.32%, #555 100.68%, transparent 101.3%),
    radial-gradient(ellipse 115.73% 105.8px at 54.12% -93.1px, transparent 98.82%, #555 99.39%, #555 100.61%, transparent 101.18%),
    radial-gradient(ellipse 118% 64.3px at 47.5% 65.3px, transparent 98.06%, #555 98.99%, #555 101.01%, transparent 101.94%),
    radial-gradient(ellipse 117.34% 80.4px at 51.84% -71.6px, transparent 98.44%, #555 99.19%, #555 100.81%, transparent 101.56%),
    radial-gradient(ellipse 114.04% 67.1px at 47.08% 68.1px, transparent 98.14%, #555 99.03%, #555 100.97%, transparent 101.86%),
    radial-gradient(ellipse 104.89% 105.7px at 48.1% -91.4px, transparent 98.82%, #555 99.39%, #555 100.61%, transparent 101.18%),
    radial-gradient(ellipse 125.25% 115.8px at 61.86% 116.8px, transparent 98.92%, #555 99.44%, #555 100.56%, transparent 101.08%),
    radial-gradient(ellipse 194.53% 194.7px at 58.56% -184.9px, transparent 99.36%, #555 99.67%, #555 100.33%, transparent 100.64%),
    radial-gradient(ellipse 205.95% 245.5px at 43.66% 246.5px, transparent 99.49%, #555 99.74%, #555 100.26%, transparent 100.51%),
    radial-gradient(ellipse 201.69% 179.6px at 55.48% -172px, transparent 99.3%, #555 99.64%, #555 100.36%, transparent 100.7%),
    radial-gradient(ellipse 231.75% 237.9px at 50.84% 238.9px, transparent 99.47%, #555 99.73%, #555 100.27%, transparent 100.53%),
    radial-gradient(ellipse 219.27% 262.1px at 46.42% -253.4px, transparent 99.52%, #555 99.75%, #555 100.25%, transparent 100.48%),
    radial-gradient(ellipse 443.66% 135.4px at 109.99% 136.4px, transparent 99.08%, #555 99.52%, #555 100.48%, transparent 100.92%),
    linear-gradient(to bottom left, transparent 23.6%, #555 38%, #555 62%, transparent 76.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 15.6%, #555 34.4%, #555 65.6%, transparent 84.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -32.8%, #555 12.4%, #555 87.6%, transparent 132.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 15.1%, #555 34.1%, #555 65.9%, transparent 84.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -22.4%, #555 17.1%, #555 82.9%, transparent 122.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -25.1%, #555 15.9%, #555 84.1%, transparent 125.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 12.5%, #555 32.9%, #555 67.1%, transparent 87.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -43.7%, #555 7.4%, #555 92.6%, transparent 143.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -21.7%, #555 17.4%, #555 82.6%, transparent 121.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -7%, #555 24.1%, #555 75.9%, transparent 107%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 21.2%, #555 36.9%, #555 63.1%, transparent 78.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.8%, #555 33.6%, #555 66.4%, transparent 86.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 16.8%, #555 34.9%, #555 65.1%, transparent 83.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 19.5%, #555 36.1%, #555 63.9%, transparent 80.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 8.95% 17.7px, 8.31% 13.8px, 4.96% 8.2px, 6.23% 9.8px, 5.35% 9.2px, 9.16% 15.3px, 8.4% 16.5px, 9.1% 10.7px, 10.84% 11.1px, 8.1% 8.6px, 9.33% 7.6px, 10.87% 9.7px, 2.77% 7.1px, 2.3px 4.7px, 5.7px 5.7px, 1.9px 2.8px, 4.6px 4.6px, 0.7px 3.9px, 5.5px 5.5px, 1px 6.2px, 4.4px 4.4px, 1.8px 3.1px, 5.9px 5.9px, 1px 2.7px, 5.5px 5.5px, 0.8px 4.6px, 4.9px 4.9px, 0.8px 2.4px, 5.9px 5.9px, 1.7px 2.9px, 5.8px 5.8px, 0.6px 4.3px, 5.3px 5.3px, 0.8px 6.9px, 6px 6px, 1px 4.4px, 6px 6px, 1px 3px, 4.8px 4.8px, 1px 2.7px, 4.8px 4.8px, 1px 2.8px, 5.1px 5.1px, 2.1px 4.8px, 4.3px 4.3px, 1px 4.6px, 5.3px 5.3px, 1.6px 6px, 5.1px 5.1px, 1.8px 5px, 6.2px 6.2px, 1.9px 6.3px, 5.3px 5.3px !important;
  background-position: -0.1% 14.6px, 9.46% 25.2px, 17.68% 23.7px, 23.01% 30px, 29.19% 25.6px, 36.1% 30.7px, 45.61% 16.1px, 55% 21.3px, 66.07% 20.4px, 75.69% 29.5px, 85.45% 26.4px, 97.19% 29.6px, 100.09% 25.6px, 1.78% 21.4px, 1.83% 25.5px, 7.33% 16.9px, 7.41% 13.1px, 13.25% 38px, 13.02% 41.4px, 18.54% 18.9px, 18.46% 14.9px, 22.66% 35.6px, 22.35% 38px, 27.32% 31px, 27.19% 25.9px, 31.81% 29.3px, 31.68% 33.4px, 37.81% 44.8px, 37.85% 46.7px, 43.49% 23.9px, 43.66% 26.1px, 49.21% 19.7px, 49.26% 23.5px, 54.83% 24px, 54.91% 18.4px, 60.13% 20px, 60.14% 14.4px, 65.1% 22px, 65.05% 24.5px, 71.28% 31.8px, 71.38% 27.4px, 76.08% 35.8px, 76.18% 38.2px, 81.58% 27.5px, 81.81% 31.7px, 85.34% 25.2px, 85.52% 20.3px, 86.36% 25.5px, 86.61% 20.8px, 92.22% 38.3px, 92.55% 42.7px, 97.12% 31.8px, 97.41% 37.5px !important;
}

#outer #main.dashboard.works-drafts > h2.heading:before,
#outer #main.dashboard.works-drafts .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.2px at 27.31% 52.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at 18.58% 41.1px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.4px at left 37.92% bottom 34.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at left 22.5% bottom 43.1px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.4px at 54.89% 45.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.5px at left 92.31% bottom 38.2px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.7px at 7.59% 39.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4px at 85.35% 47px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4px at left 76.06% bottom 43.2px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.8px at 64.98% 50.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4px at 86.43% 47.4px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.6px at left 81.68% bottom 50.1px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.3px at 2.08% 52.4px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.3px at 43.69% 53px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.8px at 71.29% 53.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.1px at 49.26% 50.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.2px at left 13.2% bottom 39.8px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.4px at 60.09% 41.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4px at left 97.19% bottom 43.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.9px at left 31.76% bottom 48.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100% !important;
}

#outer #main.dashboard.works-drafts > h2.heading:hover:before,
#outer #main.dashboard.works-drafts .primary.header h2.heading:hover:before {
  background-size: 100% 999px, 100% 549.5px, 100% 339.3px, 100% 359.7px, 100% 321.4px, 100% 197.3px, 100% 171.7px, 100% 172.7px, 100% 150px, 100% 149px, 100% 124.1px, 100% 114px, 100% 107.6px, 100% 101px, 100% 94.2px, 100% 83.2px, 100% 61.8px, 100% 59.3px, 100% 57.5px, 100% 59.1px !important;
}

#outer #main.dashboard.series-index > h2.heading:after,
#outer #main.dashboard.series-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 108.11% 95.2px at 50.53% 96.2px, transparent 98.69%, #555 99.32%, #555 100.68%, transparent 101.31%),
    radial-gradient(ellipse 128.06% 149px at 58.12% -132.2px, transparent 99.16%, #555 99.56%, #555 100.44%, transparent 100.84%),
    radial-gradient(ellipse 163.2% 160.3px at 53.3% 161.3px, transparent 99.22%, #555 99.59%, #555 100.41%, transparent 100.78%),
    radial-gradient(ellipse 170.01% 96.5px at 49.35% -91.5px, transparent 98.71%, #555 99.33%, #555 100.67%, transparent 101.29%),
    radial-gradient(ellipse 194.96% 114.6px at 57.77% 115.6px, transparent 98.91%, #555 99.43%, #555 100.57%, transparent 101.09%),
    radial-gradient(ellipse 234.67% 194.1px at 50% -188.9px, transparent 99.36%, #555 99.67%, #555 100.33%, transparent 100.64%),
    radial-gradient(ellipse 192.6% 162px at 41.23% 163px, transparent 99.23%, #555 99.6%, #555 100.4%, transparent 100.77%),
    radial-gradient(ellipse 163.07% 116.7px at 50.15% -110.4px, transparent 98.93%, #555 99.44%, #555 100.56%, transparent 101.07%),
    radial-gradient(ellipse 148.97% 120.5px at 45.5% 121.5px, transparent 98.96%, #555 99.46%, #555 100.54%, transparent 101.04%),
    radial-gradient(ellipse 120.17% 94.9px at 44.23% -83.6px, transparent 98.68%, #555 99.32%, #555 100.68%, transparent 101.32%),
    radial-gradient(ellipse 111.29% 71.8px at 52.02% 72.8px, transparent 98.26%, #555 99.1%, #555 100.9%, transparent 101.74%),
    radial-gradient(ellipse 126.39% 91.4px at 54.11% -82.1px, transparent 98.63%, #555 99.29%, #555 100.71%, transparent 101.37%),
    radial-gradient(ellipse 157.99% 113.7px at 57.02% 114.7px, transparent 98.9%, #555 99.43%, #555 100.57%, transparent 101.1%),
    radial-gradient(ellipse 171.2% 104.2px at 46.71% -98.3px, transparent 98.8%, #555 99.38%, #555 100.62%, transparent 101.2%),
    radial-gradient(ellipse 366.74% 161.2px at 112.92% 162.2px, transparent 99.22%, #555 99.6%, #555 100.4%, transparent 100.78%),
    linear-gradient(to bottom left, transparent -38%, #555 10%, #555 90%, transparent 138%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 31.5%, #555 41.6%, #555 58.4%, transparent 68.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 2.1%, #555 28.2%, #555 71.8%, transparent 97.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 14.5%, #555 33.9%, #555 66.1%, transparent 85.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 26.4%, #555 39.3%, #555 60.7%, transparent 73.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 26.7%, #555 39.4%, #555 60.6%, transparent 73.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -28.2%, #555 14.4%, #555 85.6%, transparent 128.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 10.3%, #555 31.9%, #555 68.1%, transparent 89.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 27.3%, #555 39.7%, #555 60.3%, transparent 72.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -30.7%, #555 13.3%, #555 86.7%, transparent 130.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -34.7%, #555 11.5%, #555 88.5%, transparent 134.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -36.6%, #555 10.6%, #555 89.4%, transparent 136.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 31.5%, #555 41.6%, #555 58.4%, transparent 68.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -23.9%, #555 16.4%, #555 83.6%, transparent 123.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 20.9%, #555 36.8%, #555 63.2%, transparent 79.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -2.1%, #555 26.3%, #555 73.7%, transparent 102.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -21.5%, #555 17.5%, #555 82.5%, transparent 121.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 8% 12.5px, 10.57% 17.7px, 8.93% 10.4px, 5.16% 6.1px, 5.34% 6.8px, 7.52% 6.2px, 7.64% 9.4px, 6.51% 7.3px, 7.35% 10px, 7.18% 12.3px, 5.87% 9.8px, 6.57% 10.3px, 6.54% 9.3px, 5.53% 6.9px, 3.99% 15.5px, 0.6px 2.9px, 5.9px 5.9px, 3.4px 5.9px, 5.3px 5.3px, 1.2px 3.6px, 4.7px 4.7px, 1.7px 4.4px, 4.6px 4.6px, 1px 2.9px, 4.3px 4.3px, 2.5px 6.3px, 4.4px 4.4px, 2.6px 6px, 4.8px 4.8px, 1px 3.8px, 4.7px 4.7px, 1px 4.8px, 4.8px 4.8px, 0.7px 6.2px, 4.9px 4.9px, 1.6px 2.6px, 4.8px 4.8px, 2.7px 5.6px, 6px 6px, 0.7px 4.5px, 5.3px 5.3px, 0.7px 3.3px, 5.3px 5.3px, 0.6px 6.7px, 4.3px 4.3px, 3.8px 4.8px, 5.7px 5.7px, 1px 2.9px, 5.3px 5.3px, 0.8px 2.9px, 4.3px 4.3px, 1px 6.4px, 5.8px 5.8px, 1px 4px, 4.5px 4.5px, 2px 5.8px, 4.4px 4.4px, 1.1px 5.5px, 5.9px 5.9px, 0.8px 3.7px, 5.7px 5.7px !important;
  background-position: -0.1% 13.7px, 8.64% 23.7px, 19.9% 23.1px, 28.33% 29.3px, 33.65% 24.5px, 40.02% 27px, 48.02% 23.4px, 55.42% 30.8px, 62.75% 25.5px, 70.36% 29.4px, 76.82% 21.6px, 83.48% 28.1px, 90.29% 23.3px, 96.06% 26.1px, 100.09% 18.6px, 2.42% 13.2px, 2.11% 7.7px, 6.15% 11.9px, 6.34% 7.3px, 11.92% 39px, 11.69% 42.1px, 17.23% 35.8px, 17.28% 39.7px, 18.2% 29.6px, 18.09% 25.7px, 22.04% 24.4px, 22.16% 30.2px, 26.5% 29.7px, 26.27% 35.1px, 30.53% 29.8px, 30.48% 25.6px, 35.08% 25.5px, 35.04% 29.8px, 39.25% 31.5px, 39.15% 37.3px, 45.11% 26.7px, 45.26% 28.7px, 46.06% 19.5px, 45.83% 14.2px, 49.85% 26.6px, 49.78% 30.7px, 55.18% 37.2px, 55.27% 40px, 60.71% 20.1px, 60.79% 16.2px, 64.45% 31.3px, 64.16% 35.3px, 69.97% 36.5px, 70.1% 31.7px, 75.8% 22.7px, 75.81% 25.2px, 77.09% 18.7px, 77.19% 13.3px, 82.75% 36.5px, 82.84% 40.1px, 87.9% 24.3px, 87.84% 29.6px, 93.02% 26.4px, 93.31% 20.9px, 98.76% 17.2px, 98.9% 12px !important;
}

#outer #main.dashboard.series-index > h2.heading:before,
#outer #main.dashboard.series-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.4px at 45.85% 41.2px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4px at 6.55% 33.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.3px at 77.04% 40.2px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.2px at left 64.09% bottom 45.9px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4px at left 49.78% bottom 50.7px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.8px at left 35.11% bottom 51.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.5px at 60.75% 42.3px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.6px at 18.22% 51.8px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.4px at 93.07% 47.9px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.7px at 30.56% 51.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.6px at left 87.69% bottom 52.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.3px at 98.65% 38.8px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at left 39.2% bottom 44.3px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at 2.37% 34.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.8px at left 45.29% bottom 52.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.5px at 75.71% 51.3px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.7px at left 82.71% bottom 41.6px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.7px at left 17.42% bottom 42px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.7px at left 11.85% bottom 39.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.6px at left 22.27% bottom 51.6px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4px at left 70% bottom 49.7px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4px at left 55.25% bottom 41.4px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.8px at left 26.37% bottom 46.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.series-index > h2.heading:hover:before,
#outer #main.dashboard.series-index .primary.header h2.heading:hover:before {
  background-size: 100% 787.5px, 100% 447.3px, 100% 480.8px, 100% 387.9px, 100% 340.5px, 100% 302.1px, 100% 211.6px, 100% 236.6px, 100% 187px, 100% 187.9px, 100% 163.6px, 100% 114.3px, 100% 117.3px, 100% 80.3px, 100% 107.3px, 100% 98.8px, 100% 74.4px, 100% 71.3px, 100% 62.1px, 100% 75px, 100% 68.6px, 100% 52.7px, 100% 54.5px !important;
}

#outer #main.dashboard.bookmarks-index > h2.heading:after,
#outer #main.dashboard.bookmarks-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 86.71% 62.8px at 47.65% 63.8px, transparent 98.01%, #555 98.96%, #555 101.04%, transparent 101.99%),
    radial-gradient(ellipse 87.21% 68.6px at 52.53% -54.5px, transparent 98.18%, #555 99.05%, #555 100.95%, transparent 101.82%),
    radial-gradient(ellipse 87.07% 64.4px at 47.47% 65.4px, transparent 98.06%, #555 98.99%, #555 101.01%, transparent 101.94%),
    radial-gradient(ellipse 82.48% 54.4px at 50% -43px, transparent 97.7%, #555 98.8%, #555 101.2%, transparent 102.3%),
    radial-gradient(ellipse 96.57% 111.8px at 57.63% 112.8px, transparent 98.88%, #555 99.42%, #555 100.58%, transparent 101.12%),
    radial-gradient(ellipse 105.06% 62.7px at 46.83% -53.7px, transparent 98.01%, #555 98.96%, #555 101.04%, transparent 101.99%),
    radial-gradient(ellipse 90.38% 70.1px at 45.59% 71.1px, transparent 98.22%, #555 99.07%, #555 100.93%, transparent 101.78%),
    radial-gradient(ellipse 83.34% 82.3px at 50% -65.6px, transparent 98.48%, #555 99.21%, #555 100.79%, transparent 101.52%),
    radial-gradient(ellipse 82.3% 50.7px at 50% 51.7px, transparent 97.53%, #555 98.72%, #555 101.28%, transparent 102.47%),
    radial-gradient(ellipse 97.55% 117.5px at 58.17% -94.1px, transparent 98.94%, #555 99.45%, #555 100.55%, transparent 101.06%),
    radial-gradient(ellipse 125.01% 144.4px at 53.41% 145.4px, transparent 99.13%, #555 99.55%, #555 100.45%, transparent 100.87%),
    radial-gradient(ellipse 124.96% 76.9px at 47.33% -69.2px, transparent 98.37%, #555 99.15%, #555 100.85%, transparent 101.63%),
    radial-gradient(ellipse 106.3% 85.1px at 44.68% 86.1px, transparent 98.53%, #555 99.24%, #555 100.76%, transparent 101.47%),
    radial-gradient(ellipse 130.1% 60.1px at 68.34% -49.2px, transparent 97.92%, #555 98.92%, #555 101.08%, transparent 102.08%),
    linear-gradient(to bottom left, transparent 19.1%, #555 35.9%, #555 64.1%, transparent 80.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 25.8%, #555 39%, #555 61%, transparent 74.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 25.6%, #555 38.9%, #555 61.1%, transparent 74.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 18.5%, #555 35.7%, #555 64.3%, transparent 81.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 15.8%, #555 34.4%, #555 65.6%, transparent 84.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 23%, #555 37.7%, #555 62.3%, transparent 77%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 21.7%, #555 37.2%, #555 62.8%, transparent 78.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -12.4%, #555 21.6%, #555 78.4%, transparent 112.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 15%, #555 34.1%, #555 65.9%, transparent 85%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 17.9%, #555 35.4%, #555 64.6%, transparent 82.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 16%, #555 34.6%, #555 65.4%, transparent 84%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 30.6%, #555 41.2%, #555 58.8%, transparent 69.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 16.1%, #555 34.6%, #555 65.4%, transparent 83.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 28.8%, #555 40.4%, #555 59.6%, transparent 71.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -9.2%, #555 23.1%, #555 76.9%, transparent 109.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 22.3%, #555 37.4%, #555 62.6%, transparent 77.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 30.8%, #555 41.3%, #555 58.7%, transparent 69.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -17.3%, #555 19.4%, #555 80.6%, transparent 117.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -25.9%, #555 15.5%, #555 84.5%, transparent 125.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 27%, #555 39.5%, #555 60.5%, transparent 73%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -8.9%, #555 23.2%, #555 76.8%, transparent 108.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -10.6%, #555 22.5%, #555 77.5%, transparent 110.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 6.58% 14px, 7.15% 15.1px, 6.72% 14.3px, 5.99% 12.4px, 10.52% 23.4px, 5.43% 10.1px, 7.05% 15.4px, 8.98% 17.7px, 5.6% 11.7px, 10.95% 24.4px, 10.5% 15.4px, 5.6% 8.7px, 7.27% 13.8px, 4.2% 11.9px, 2px 4.3px, 5.4px 5.4px, 2.5px 5.8px, 5.7px 5.7px, 2.7px 4px, 4.3px 4.3px, 1.8px 5.7px, 5.2px 5.2px, 1.7px 6.2px, 6.1px 6.1px, 2.3px 4.4px, 4.6px 4.6px, 2.2px 4.2px, 5.9px 5.9px, 0.9px 4.9px, 5.3px 5.3px, 1.7px 3.6px, 4.9px 4.9px, 2.1px 3.1px, 6.1px 6.1px, 1px 4.2px, 4.9px 4.9px, 1.7px 5.3px, 4.9px 4.9px, 4.3px 3.8px, 5.1px 5.1px, 1.7px 4.7px, 5.7px 5.7px, 3.3px 4.3px, 5.6px 5.6px, 0.9px 5.7px, 4.6px 4.6px, 1px 4.2px, 6.1px 6.1px, 2.2px 4.3px, 6px 6px, 3.3px 5.7px, 5.8px 5.8px, 0.8px 4.1px, 4.9px 4.9px, 0.7px 5.1px, 5.6px 5.6px, 2.6px 6.2px, 4.4px 4.4px, 1px 4.2px, 5.1px 5.1px, 1px 2.5px, 5.2px 5.2px !important;
  background-position: -0.1% 15.6px, 6.79% 27.5px, 14.23% 20.5px, 21.08% 32.8px, 28.64% 11.4px, 38.03% 20.3px, 44.34% 11.3px, 52.82% 24.7px, 60.25% 15px, 69.96% 24.7px, 81.64% 22.9px, 88.33% 31.5px, 95.77% 24.1px, 100.09% 34.4px, 1.02% 20.6px, 1.05% 24.3px, 6.6% 31.6px, 6.28% 36.8px, 12.47% 36.5px, 12.63% 39.8px, 16.31% 15.8px, 16.35% 11.1px, 21.44% 42.4px, 21.18% 48px, 26.49% 22.8px, 26.25% 18.8px, 32.65% 13.1px, 32.39% 16.6px, 37% 22.1px, 37.03% 17.2px, 42.73% 15px, 42.87% 18.1px, 47.3% 16.3px, 47.52% 11px, 51.01% 39.6px, 51% 43.4px, 56.42% 23.9px, 56.3% 19.6px, 57.39% 17.9px, 57.06% 13.9px, 63.57% 28.6px, 63.77% 23.5px, 64.41% 38.9px, 64.16% 42.3px, 70.62% 40.4px, 70.62% 36.2px, 71.59% 43.7px, 71.69% 47.6px, 75.87% 27.6px, 76.17% 31.2px, 76.89% 25.6px, 77.22% 30.6px, 77.83% 24.2px, 78.01% 27.9px, 83.39% 28.2px, 83.61% 23px, 88.97% 25.8px, 88.86% 21.9px, 94.06% 28px, 94.14% 31.7px, 97.9% 41.8px, 98.2% 37.2px !important;
}

#outer #main.dashboard.bookmarks-index > h2.heading:before,
#outer #main.dashboard.bookmarks-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.3px at left 77.07% bottom 50.5px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.6px at left 12.78% bottom 42.1px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at left 77.88% bottom 53.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.3px at 32.48% 43.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.1px at 37.09% 43.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.1px at 1.28% 51px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.5px at 47.54% 38.1px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4.2px at 83.44% 49.8px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4px at left 93.93% bottom 49.7px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.7px at 26.35% 45.1px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4px at left 97.97% bottom 44.2px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.2px at left 64.09% bottom 38.9px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at 88.7% 48.1px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.2px at 63.7% 50.3px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.4px at left 21.34% bottom 32.9px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.7px at left 70.53% bottom 45.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.2px at left 6.5% bottom 44.4px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.4px at left 76.03% bottom 49.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.8px at 42.9% 44.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.8px at 56.28% 46px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.5px at left 71.57% bottom 33.4px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.9px at 57.03% 40.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4px at 16.51% 37.7px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.9px at left 50.99% bottom 38.2px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 100% !important;
}

#outer #main.dashboard.bookmarks-index > h2.heading:hover:before,
#outer #main.dashboard.bookmarks-index .primary.header h2.heading:hover:before {
  background-size: 100% 952.8px, 100% 655px, 100% 650.1px, 100% 396.6px, 100% 332.1px, 100% 337.7px, 100% 215.2px, 100% 237.4px, 100% 215.4px, 100% 166.1px, 100% 141.9px, 100% 112.1px, 100% 123.2px, 100% 120.1px, 100% 78.1px, 100% 90.5px, 100% 87.7px, 100% 88.1px, 100% 74.7px, 100% 70.8px, 100% 50px, 100% 54.3px, 100% 48.7px, 100% 46.1px !important;
}

#outer #main.dashboard.collections-index > h2.heading:after,
#outer #main.dashboard.collections-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 157.51% 93.7px at 51.55% -87.9px, transparent 98.67%, #555 99.31%, #555 100.69%, transparent 101.33%),
    radial-gradient(ellipse 160.9% 130.9px at 49.01% 131.9px, transparent 99.04%, #555 99.5%, #555 100.5%, transparent 100.96%),
    radial-gradient(ellipse 165.94% 115px at 52.76% -108.4px, transparent 98.91%, #555 99.43%, #555 100.57%, transparent 101.09%),
    radial-gradient(ellipse 202.34% 193.5px at 56.88% 194.5px, transparent 99.35%, #555 99.66%, #555 100.34%, transparent 100.65%),
    radial-gradient(ellipse 205.99% 182.6px at 43.95% -175px, transparent 99.32%, #555 99.64%, #555 100.36%, transparent 100.68%),
    radial-gradient(ellipse 201.57% 176.3px at 54.88% 177.3px, transparent 99.29%, #555 99.63%, #555 100.37%, transparent 100.71%),
    radial-gradient(ellipse 201.55% 136.1px at 45.45% -130.3px, transparent 99.08%, #555 99.52%, #555 100.48%, transparent 100.92%),
    radial-gradient(ellipse 154.9% 160.7px at 41.75% 161.7px, transparent 99.22%, #555 99.6%, #555 100.4%, transparent 100.78%),
    radial-gradient(ellipse 141.63% 103.7px at 53.74% -95.4px, transparent 98.79%, #555 99.37%, #555 100.63%, transparent 101.21%),
    radial-gradient(ellipse 185.18% 132.4px at 60.1% 133.4px, transparent 99.06%, #555 99.51%, #555 100.49%, transparent 100.94%),
    radial-gradient(ellipse 235.41% 223.2px at 50% -217.3px, transparent 99.44%, #555 99.71%, #555 100.29%, transparent 100.56%),
    radial-gradient(ellipse 225.68% 148px at 48.45% 149px, transparent 99.16%, #555 99.56%, #555 100.44%, transparent 100.84%),
    radial-gradient(ellipse 205.91% 154.1px at 46.98% -148.2px, transparent 99.19%, #555 99.58%, #555 100.42%, transparent 100.81%),
    radial-gradient(ellipse 162.35% 136.2px at 41.94% 137.2px, transparent 99.08%, #555 99.52%, #555 100.48%, transparent 100.92%),
    radial-gradient(ellipse 817.27% 106.2px at 293.96% -91.4px, transparent 98.82%, #555 99.39%, #555 100.61%, transparent 101.18%),
    linear-gradient(to bottom left, transparent 16.3%, #555 34.7%, #555 65.3%, transparent 83.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 4.9%, #555 29.5%, #555 70.5%, transparent 95.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 20.7%, #555 36.7%, #555 63.3%, transparent 79.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -29.5%, #555 13.9%, #555 86.1%, transparent 129.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 20.2%, #555 36.5%, #555 63.5%, transparent 79.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 0.1%, #555 27.3%, #555 72.7%, transparent 99.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -17.7%, #555 19.2%, #555 80.8%, transparent 117.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 27.5%, #555 39.8%, #555 60.2%, transparent 72.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.3%, #555 33.3%, #555 66.7%, transparent 86.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 13.5%, #555 33.4%, #555 66.6%, transparent 86.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -39.4%, #555 9.4%, #555 90.6%, transparent 139.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -25.5%, #555 15.7%, #555 84.3%, transparent 125.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -49.3%, #555 4.9%, #555 95.1%, transparent 149.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 5.41% 6.8px, 7.39% 8.4px, 6.3% 7.6px, 8.69% 9.5px, 8.06% 8.6px, 7.95% 8.4px, 6.14% 6.8px, 9.43% 13.4px, 6.66% 9.4px, 6.5% 8.8px, 8.62% 6.9px, 5.96% 5.7px, 6.8% 6.9px, 7.63% 10.6px, 1.18% 15.8px, 1.7px 5.5px, 6.1px 6.1px, 1.3px 5.5px, 5.2px 5.2px, 1px 3.2px, 5.6px 5.6px, 1px 4.9px, 5.5px 5.5px, 1px 4.5px, 4.7px 4.7px, 1px 4.9px, 5px 5px, 1px 3.5px, 4.6px 4.6px, 2px 6.7px, 4.8px 4.8px, 0.7px 3.5px, 5.4px 5.4px, 2px 5.1px, 4.2px 4.2px, 1px 6.1px, 5.7px 5.7px, 1px 4px, 5.6px 5.6px, 1.1px 4.1px, 6px 6px, 1px 3.2px, 4.7px 4.7px, 0.8px 4.4px, 4.6px 4.6px, 1px 3.5px, 5px 5px, 2.7px 6.1px, 5.7px 5.7px, 1.6px 5.2px, 4.8px 4.8px, 1.6px 4.3px, 5.3px 5.3px, 0.6px 3.1px, 5.2px 5.2px, 0.8px 2.4px, 4.9px 4.9px, 0.6px 6.7px, 5.8px 5.8px !important;
  background-position: -0.1% 29.3px, 5.55% 24px, 13.18% 30.5px, 20.23% 24.1px, 29.35% 25.7px, 37.87% 19.3px, 45.41% 22.1px, 53.64% 16.4px, 61.96% 27.8px, 68.78% 23px, 77.29% 25.9px, 84.07% 22.6px, 91.04% 25.2px, 99.02% 20.8px, 100.09% 22.4px, 1.97% 29.5px, 1.63% 23.9px, 6.61% 27.2px, 6.56% 32.2px, 7.71% 22.3px, 7.58% 17.2px, 13.48% 34.6px, 13.36% 39px, 18.86% 31.6px, 18.76% 35.7px, 23.69% 20.2px, 23.57% 15.6px, 28.04% 27.9px, 27.94% 23.7px, 33.65% 30.2px, 33.74% 36.4px, 39.81% 17px, 39.84% 12px, 40.88% 16.1px, 41.01% 12.4px, 44.97% 27.8px, 44.97% 33.5px, 48.99% 22.1px, 48.95% 25.7px, 52.6% 13.3px, 52.49% 7.7px, 56.95% 25px, 56.94% 27.8px, 61.2% 31.7px, 61.17% 27.6px, 65.82% 23.1px, 65.84% 18.5px, 69.84% 25.3px, 69.69% 30.8px, 75.19% 31.7px, 75.14% 36.5px, 81.3% 23.9px, 81.55% 27.6px, 82.2% 23.6px, 82.4% 26.3px, 88.58% 31px, 88.81% 33px, 93.76% 15.6px, 94.01% 10.2px !important;
}

#outer #main.dashboard.collections-index > h2.heading:before,
#outer #main.dashboard.collections-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.5px at 41.05% 38.5px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.8px at left 75.03% bottom 45.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.2px at 48.96% 52.5px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4px at left 81.4% bottom 53.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.1px at 39.89% 38.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4px at left 6.76% bottom 49.2px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.8px at left 88.64% bottom 48.6px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at 28.03% 50px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at 52.48% 34.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at 7.8% 44px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.2px at left 45% bottom 47.7px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.8px at left 18.89% bottom 45.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.3px at 93.78% 37.1px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.8px at left 33.81% bottom 45.2px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at 1.9% 51px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.7px at 61.12% 53.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4px at 82.25% 52.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.9px at 65.77% 45px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.3px at left 69.58% bottom 50.3px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.8px at left 56.91% bottom 53.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.9px at 23.69% 42.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at left 13.54% bottom 42.2px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100% !important;
}

#outer #main.dashboard.collections-index > h2.heading:hover:before,
#outer #main.dashboard.collections-index .primary.header h2.heading:hover:before {
  background-size: 100% 673.8px, 100% 677.4px, 100% 562.9px, 100% 432.2px, 100% 289.4px, 100% 269.3px, 100% 233.7px, 100% 216.5px, 100% 133.3px, 100% 149.6px, 100% 135.8px, 100% 118.9px, 100% 93.5px, 100% 103.2px, 100% 99.6px, 100% 100.7px, 100% 89.6px, 100% 73.5px, 100% 73.1px, 100% 71.4px, 100% 53.7px, 100% 51.8px !important;
}

#outer #main.dashboard.inbox-show > h2.heading:after,
#outer #main.dashboard.inbox-show .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 123.28% 102px at 53.98% -91.2px, transparent 98.78%, #555 99.36%, #555 100.64%, transparent 101.22%),
    radial-gradient(ellipse 118.85% 97.5px at 44.42% 98.5px, transparent 98.72%, #555 99.33%, #555 100.67%, transparent 101.28%),
    radial-gradient(ellipse 94.82% 81.3px at 44.54% -65.7px, transparent 98.46%, #555 99.2%, #555 100.8%, transparent 101.54%),
    radial-gradient(ellipse 94.59% 96.9px at 55.14% 97.9px, transparent 98.71%, #555 99.33%, #555 100.67%, transparent 101.29%),
    radial-gradient(ellipse 134.94% 137.1px at 63.59% -120.4px, transparent 99.09%, #555 99.53%, #555 100.47%, transparent 100.91%),
    radial-gradient(ellipse 172.43% 134.4px at 46.55% 135.4px, transparent 99.07%, #555 99.52%, #555 100.48%, transparent 100.93%),
    radial-gradient(ellipse 132.54% 80.4px at 41.75% -71.7px, transparent 98.44%, #555 99.19%, #555 100.81%, transparent 101.56%),
    radial-gradient(ellipse 117.2% 77.3px at 51.57% 78.3px, transparent 98.38%, #555 99.16%, #555 100.84%, transparent 101.62%),
    radial-gradient(ellipse 130.99% 141.9px at 53.36% -129px, transparent 99.12%, #555 99.54%, #555 100.46%, transparent 100.88%),
    radial-gradient(ellipse 121.51% 86.4px at 43.82% 87.4px, transparent 98.55%, #555 99.25%, #555 100.75%, transparent 101.45%),
    radial-gradient(ellipse 92.77% 50.8px at 43.65% -40.1px, transparent 97.54%, #555 98.72%, #555 101.28%, transparent 102.46%),
    radial-gradient(ellipse 91.17% 78.7px at 54.75% 79.7px, transparent 98.41%, #555 99.17%, #555 100.83%, transparent 101.59%),
    radial-gradient(ellipse 91.03% 74px at 45.26% -58.8px, transparent 98.31%, #555 99.12%, #555 100.88%, transparent 101.69%),
    radial-gradient(ellipse 90.18% 60.7px at 54.5% 61.7px, transparent 97.94%, #555 98.93%, #555 101.07%, transparent 102.06%),
    linear-gradient(to bottom right, transparent 11%, #555 32.3%, #555 67.7%, transparent 89%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -11.2%, #555 22.2%, #555 77.8%, transparent 111.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 9.9%, #555 31.8%, #555 68.2%, transparent 90.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 4.6%, #555 29.4%, #555 70.6%, transparent 95.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 29.9%, #555 40.9%, #555 59.1%, transparent 70.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.8%, #555 33.5%, #555 66.5%, transparent 86.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -44.1%, #555 7.2%, #555 92.8%, transparent 144.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 26.2%, #555 39.2%, #555 60.8%, transparent 73.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -17.7%, #555 19.2%, #555 80.8%, transparent 117.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 23.9%, #555 38.1%, #555 61.9%, transparent 76.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -13.2%, #555 21.3%, #555 78.7%, transparent 113.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -40.6%, #555 8.8%, #555 91.2%, transparent 140.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -28.6%, #555 14.3%, #555 85.7%, transparent 128.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 17.1%, #555 35%, #555 65%, transparent 82.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -4%, #555 25.5%, #555 74.5%, transparent 104%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 7.53% 11.8px, 7.46% 12.8px, 7.8% 16.7px, 9.31% 19.5px, 9.23% 17.6px, 7.09% 8.3px, 5.51% 9.7px, 6% 9.4px, 9.85% 13.9px, 6.46% 11.3px, 4.97% 11.7px, 7.84% 17px, 7.39% 16.1px, 6.11% 13.6px, 1.7px 2.6px, 6.1px 6.1px, 0.9px 5.1px, 5px 5px, 1.7px 2.3px, 5px 5px, 1.2px 6.5px, 6.1px 6.1px, 1px 4.2px, 4.2px 4.2px, 3.1px 5.7px, 4.9px 4.9px, 1.6px 6.1px, 5.7px 5.7px, 0.6px 2.9px, 6.1px 6.1px, 1px 2.7px, 4.4px 4.4px, 2.6px 5.3px, 4.4px 4.4px, 1px 2.8px, 5px 5px, 1px 4.9px, 4.7px 4.7px, 1px 3.5px, 5.6px 5.6px, 0.8px 3.7px, 6.1px 6.1px, 2.3px 5.8px, 5.6px 5.6px, 0.9px 5.4px, 6px 6px, 0.6px 4.9px, 4.3px 4.3px, 0.7px 5.4px, 4.8px 4.8px, 1px 3px, 4.3px 4.3px, 2.4px 2.3px, 5.5px 5.5px, 1px 3.1px, 5.2px 5.2px, 1.1px 3.8px, 5.7px 5.7px !important;
  background-position: -0.1% 27.8px, 7.84% 24px, 15.76% 29.1px, 24.42% 11.7px, 34.46% 22.7px, 43.4% 28.8px, 49.99% 31.2px, 55.91% 23.8px, 64.75% 30.3px, 72.74% 27.8px, 78.21% 32.8px, 85.84% 17.8px, 93.69% 22.7px, 100.1% 11.1px, 1.99% 33.7px, 2% 28.5px, 7.95% 29.3px, 7.87% 34px, 14.21% 31.1px, 14.29% 26.9px, 19.04% 44px, 19% 50.1px, 25.05% 11.6px, 24.98% 7.8px, 31% 15.6px, 31.2% 11.3px, 36.97% 33.2px, 37.05% 28px, 40.59% 31.1px, 40.47% 25.4px, 41.6% 31.7px, 41.55% 34px, 46.71% 28.6px, 46.9% 24.8px, 50.72% 38.9px, 50.77% 41.3px, 56.61% 20.6px, 56.65% 16.3px, 60.65% 39.3px, 60.68% 42.4px, 61.75% 37.8px, 61.9% 32.2px, 66.67% 39.5px, 66.9% 44.8px, 67.78% 35.8px, 67.95% 40.7px, 71.43% 29px, 71.55% 33.5px, 76.07% 43.2px, 76.22% 48.2px, 81.23% 19.5px, 81.31% 15.6px, 87.43% 28.4px, 87.81% 24px, 91.7% 35.9px, 91.92% 38.5px, 96.97% 12.2px, 97.07% 15.6px !important;
}

#outer #main.dashboard.inbox-show > h2.heading:before,
#outer #main.dashboard.inbox-show .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.6px at 46.91% 51px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.4px at 40.52% 52.5px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.9px at left 50.76% bottom 40.2px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.5px at 25.08% 33.9px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4.3px at left 37.12% bottom 53.2px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.6px at left 71.46% bottom 48.4px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at left 8.06% bottom 47.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.6px at left 41.59% bottom 47.8px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at 14.45% 53.4px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.3px at 96.82% 42.4px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.5px at left 19.17% bottom 30.9px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.8px at left 76.11% bottom 33.4px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.5px at 81.18% 41.8px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.8px at 31.29% 37.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.2px at left 66.82% bottom 36.5px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.2px at left 60.62% bottom 38.8px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.5px at left 61.83% bottom 48.8px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4px at left 91.72% bottom 42.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.8px at 56.62% 42.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at left 2.27% bottom 52.5px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at 87.62% 50.8px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.4px at left 67.85% bottom 40.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 100% !important;
}

#outer #main.dashboard.inbox-show > h2.heading:hover:before,
#outer #main.dashboard.inbox-show .primary.header h2.heading:hover:before {
  background-size: 100% 878px, 100% 676.5px, 100% 478.3px, 100% 290.7px, 100% 403px, 100% 296.4px, 100% 233.6px, 100% 198.7px, 100% 210.2px, 100% 136.5px, 100% 92.1px, 100% 95.1px, 100% 100px, 100% 85.3px, 100% 77.8px, 100% 70.7px, 100% 81px, 100% 69.8px, 100% 64.6px, 100% 73.9px, 100% 64.8px, 100% 48.8px !important;
}

#outer #main.dashboard.stats-index > h2.heading:after,
#outer #main.dashboard.stats-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 133.93% 102.7px at 50.23% 103.7px, transparent 98.78%, #555 99.37%, #555 100.63%, transparent 101.22%),
    radial-gradient(ellipse 103.86% 89.2px at 38.75% -71.7px, transparent 98.6%, #555 99.27%, #555 100.73%, transparent 101.4%),
    radial-gradient(ellipse 83% 51.9px at 49.61% 52.9px, transparent 97.59%, #555 98.75%, #555 101.25%, transparent 102.41%),
    radial-gradient(ellipse 83.65% 100.4px at 50% -80.2px, transparent 98.75%, #555 99.35%, #555 100.65%, transparent 101.25%),
    radial-gradient(ellipse 82.58% 56.6px at 50% 57.6px, transparent 97.79%, #555 98.85%, #555 101.15%, transparent 102.21%),
    radial-gradient(ellipse 82.85% 63.8px at 50% -50.6px, transparent 98.04%, #555 98.98%, #555 101.02%, transparent 101.96%),
    radial-gradient(ellipse 83.01% 68.7px at 50% 69.7px, transparent 98.18%, #555 99.05%, #555 100.95%, transparent 101.82%),
    radial-gradient(ellipse 84.82% 62.4px at 51.22% -49.5px, transparent 98%, #555 98.96%, #555 101.04%, transparent 102%),
    radial-gradient(ellipse 84.62% 57.4px at 48.79% 58.4px, transparent 97.82%, #555 98.87%, #555 101.13%, transparent 102.18%),
    radial-gradient(ellipse 84.38% 96.5px at 50.47% -77.1px, transparent 98.71%, #555 99.33%, #555 100.67%, transparent 101.29%),
    radial-gradient(ellipse 82.65% 43.8px at 49.54% 44.8px, transparent 97.15%, #555 98.52%, #555 101.48%, transparent 102.85%),
    radial-gradient(ellipse 90.15% 60.6px at 54.48% -48px, transparent 97.94%, #555 98.93%, #555 101.07%, transparent 102.06%),
    radial-gradient(ellipse 97.71% 57.6px at 49.42% 58.6px, transparent 97.83%, #555 98.87%, #555 101.13%, transparent 102.17%),
    radial-gradient(ellipse 100.64% 90.7px at 51.46% -77.6px, transparent 98.62%, #555 99.28%, #555 100.72%, transparent 101.38%),
    radial-gradient(ellipse 323.97% 102.1px at 155.83% 103.1px, transparent 98.78%, #555 99.36%, #555 100.64%, transparent 101.22%),
    linear-gradient(to bottom right, transparent -36.5%, #555 10.7%, #555 89.3%, transparent 136.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -52%, #555 3.6%, #555 96.4%, transparent 152%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 28.1%, #555 40%, #555 60%, transparent 71.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 26.1%, #555 39.1%, #555 60.9%, transparent 73.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 20.1%, #555 36.4%, #555 63.6%, transparent 79.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 27.3%, #555 39.7%, #555 60.3%, transparent 72.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 22.6%, #555 37.6%, #555 62.4%, transparent 77.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -35.7%, #555 11.1%, #555 88.9%, transparent 135.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -9.5%, #555 23%, #555 77%, transparent 109.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.1%, #555 33.2%, #555 66.8%, transparent 86.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -8.1%, #555 23.6%, #555 76.4%, transparent 108.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -18.7%, #555 18.8%, #555 81.2%, transparent 118.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -53.6%, #555 2.9%, #555 97.1%, transparent 153.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -1.3%, #555 26.7%, #555 73.3%, transparent 101.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 6.97% 9.1px, 7.8% 18.4px, 5.69% 11.9px, 10.91% 21.2px, 6.23% 12.8px, 7% 14.2px, 7.53% 15.1px, 6.69% 13.9px, 6.17% 13px, 10.4% 20.4px, 4.82% 10.4px, 6.11% 13.6px, 5.36% 9.7px, 8.2% 14.2px, 2.87% 14px, 0.6px 5.8px, 5.8px 5.8px, 0.5px 3.2px, 5.7px 5.7px, 2.8px 6px, 5.6px 5.6px, 2.6px 5.2px, 5.3px 5.3px, 1px 2.6px, 4.7px 4.7px, 2px 5.3px, 4.6px 4.6px, 2.7px 5.7px, 5.6px 5.6px, 1px 2.5px, 5.3px 5.3px, 1px 6.2px, 4.7px 4.7px, 1px 4px, 5.4px 5.4px, 2.1px 6.1px, 5.6px 5.6px, 0.6px 6.1px, 5px 5px, 0.9px 5.1px, 5.7px 5.7px, 1.9px 2.4px, 4.9px 4.9px, 1px 5.3px, 4.4px 4.4px, 1px 2.5px, 6px 6px, 0.8px 3.7px, 5.1px 5.1px, 1px 2.7px, 6.1px 6.1px, 0.5px 3.4px, 5.4px 5.4px, 1px 2.9px, 5.9px 5.9px, 1.1px 3.2px, 5.7px 5.7px !important;
  background-position: -0.1% 23.1px, 7.26% 19.6px, 15.18% 10.1px, 22.25% 20px, 32.58% 9.2px, 39.35% 20px, 46.94% 6.8px, 54.39% 20px, 61.03% 11.4px, 70.59% 22.4px, 77.19% 15.1px, 83.19% 23.5px, 88.79% 20px, 97.18% 27.7px, 100.09% 17.2px, 2.11% 19.2px, 1.94% 13.8px, 6.68% 30.8px, 6.42% 33.5px, 7.84% 28.6px, 7.95% 23.6px, 12.26% 26.6px, 11.96% 21.9px, 22.82% 33.9px, 22.7% 29.6px, 27.91% 36px, 28.01% 40.8px, 31.68% 8.1px, 31.42% 3.1px, 35.81% 12.8px, 35.8% 8px, 39.84% 33.1px, 39.83% 38.9px, 44.9% 12.6px, 44.91% 16.2px, 50.98% 22.7px, 50.82% 28.3px, 54.75% 26.5px, 54.72% 21.9px, 59.77% 7.6px, 59.9% 2.3px, 65.21% 31.8px, 65.45% 27.7px, 70.13% 34.8px, 70.12% 30.8px, 71.32% 34.2px, 71.36% 28.7px, 77.29% 19.1px, 77.31% 22.4px, 81.61% 36px, 81.69% 38.3px, 86.75% 17.6px, 86.85% 12.7px, 92.03% 39.5px, 92.22% 42px, 95.93% 33.5px, 95.99% 28.3px !important;
}

#outer #main.dashboard.stats-index > h2.heading:before,
#outer #main.dashboard.stats-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.7px at left 28.1% bottom 40.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at left 71.24% bottom 52.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4px at 77.19% 49px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.3px at left 95.76% bottom 52.8px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.1px at 12.14% 48.6px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.3px at 59.85% 29.2px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.8px at left 65.38% bottom 53.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.2px at left 6.64% bottom 47.7px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.1px at 44.93% 43px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.4px at left 81.52% bottom 42.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.9px at 54.7% 48.4px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.2px at left 50.81% bottom 52.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.3px at 2.19% 40.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.7px at left 39.87% bottom 42.8px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.4px at left 91.99% bottom 39px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4px at 35.87% 34.6px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.6px at left 70.03% bottom 51px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.2px at 31.51% 30px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.2px at 8.17% 50.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.1px at 86.67% 39.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at left 22.81% bottom 52.1px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 100% !important;
}

#outer #main.dashboard.stats-index > h2.heading:hover:before,
#outer #main.dashboard.stats-index .primary.header h2.heading:hover:before {
  background-size: 100% 851.6px, 100% 813.3px, 100% 459.7px, 100% 449px, 100% 348.3px, 100% 174.1px, 100% 251.2px, 100% 199.7px, 100% 159.3px, 100% 141.4px, 100% 132.9px, 100% 128.2px, 100% 93.2px, 100% 88.2px, 100% 75.1px, 100% 63px, 100% 80.1px, 100% 46.8px, 100% 69.4px, 100% 51.9px, 100% 62.5px !important;
}

#outer #main.dashboard.readings-index > h2.heading:after,
#outer #main.dashboard.readings-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 130.82% 131px at 54.19% -118.7px, transparent 99.05%, #555 99.5%, #555 100.5%, transparent 100.95%),
    radial-gradient(ellipse 163.14% 186.4px at 56.76% 187.4px, transparent 99.33%, #555 99.65%, #555 100.35%, transparent 100.67%),
    radial-gradient(ellipse 182.09% 179.1px at 48.3% -171.1px, transparent 99.3%, #555 99.64%, #555 100.36%, transparent 100.7%),
    radial-gradient(ellipse 149.18% 169.1px at 42.4% 170.1px, transparent 99.26%, #555 99.62%, #555 100.38%, transparent 100.74%),
    radial-gradient(ellipse 137.99% 77.7px at 54.24% -70.9px, transparent 98.39%, #555 99.16%, #555 100.84%, transparent 101.61%),
    radial-gradient(ellipse 165.49% 170.3px at 53.73% 171.3px, transparent 99.27%, #555 99.62%, #555 100.38%, transparent 100.73%),
    radial-gradient(ellipse 160.32% 107.4px at 45.38% -100.3px, transparent 98.84%, #555 99.39%, #555 100.61%, transparent 101.16%),
    radial-gradient(ellipse 165.08% 158.9px at 55.74% 159.9px, transparent 99.21%, #555 99.59%, #555 100.41%, transparent 100.79%),
    radial-gradient(ellipse 207.5% 163.6px at 55.59% -156.9px, transparent 99.24%, #555 99.6%, #555 100.4%, transparent 100.76%),
    radial-gradient(ellipse 234.1% 176.4px at 50% 177.4px, transparent 99.29%, #555 99.63%, #555 100.37%, transparent 100.71%),
    radial-gradient(ellipse 234.33% 183px at 50% -178px, transparent 99.32%, #555 99.64%, #555 100.36%, transparent 100.68%),
    radial-gradient(ellipse 193.34% 169.5px at 41.34% 170.5px, transparent 99.26%, #555 99.62%, #555 100.38%, transparent 100.74%),
    radial-gradient(ellipse 177.19% 101.8px at 54.46% -92.6px, transparent 98.77%, #555 99.36%, #555 100.64%, transparent 101.23%),
    linear-gradient(to bottom right, transparent -2.3%, #555 26.2%, #555 73.8%, transparent 102.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -43%, #555 7.7%, #555 92.3%, transparent 143%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 3.5%, #555 28.9%, #555 71.1%, transparent 96.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -33%, #555 12.3%, #555 87.7%, transparent 133%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -13.5%, #555 21.1%, #555 78.9%, transparent 113.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -44.6%, #555 7%, #555 93%, transparent 144.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -7.8%, #555 23.7%, #555 76.3%, transparent 107.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -3.6%, #555 25.6%, #555 74.4%, transparent 103.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 25.8%, #555 39%, #555 61%, transparent 74.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -4.7%, #555 25.1%, #555 74.9%, transparent 104.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 22.5%, #555 37.5%, #555 62.5%, transparent 77.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -41.7%, #555 8.3%, #555 91.7%, transparent 141.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -43.5%, #555 7.5%, #555 92.5%, transparent 143.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 24.9%, #555 38.6%, #555 61.4%, transparent 75.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 19.3%, #555 36.1%, #555 63.9%, transparent 80.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 8.1%, #555 30.9%, #555 69.1%, transparent 91.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 9.1% 13.3px, 10.39% 13.3px, 8.94% 9.1px, 10.3% 14.7px, 5.12% 7.8px, 9.36% 10.9px, 6.09% 8.1px, 8.75% 11px, 7.17% 7.7px, 6.85% 5.9px, 7.1% 6px, 7.97% 9.7px, 5.22% 10.2px, 1.2px 2.2px, 4.6px 4.6px, 1px 3.9px, 5.7px 5.7px, 0.6px 6px, 4.9px 4.9px, 1px 3.3px, 5.9px 5.9px, 1.2px 6.9px, 5.6px 5.6px, 0.7px 3.7px, 5.4px 5.4px, 1px 2.6px, 4.4px 4.4px, 0.9px 5.2px, 6.1px 6.1px, 0.6px 4.3px, 4.2px 4.2px, 1px 4.4px, 4.5px 4.5px, 1.1px 4.3px, 5px 5px, 2.7px 4.3px, 6.2px 6.2px, 1.1px 2.6px, 5.3px 5.3px, 1px 4.8px, 4.7px 4.7px, 2.4px 3.8px, 4.8px 4.8px, 0.6px 4.6px, 5.1px 5.1px, 0.6px 2.5px, 5.9px 5.9px, 1px 4.7px, 5px 5px, 2.4px 5.1px, 4.6px 4.6px, 2px 4px, 4.4px 4.4px, 1.5px 3px, 5.6px 5.6px, 1px 6.3px, 4.8px 4.8px !important;
  background-position: -0.1% 26.9px, 9.85% 19px, 20.91% 24.5px, 30.99% 17.8px, 39.96% 30.5px, 47.28% 23.4px, 55.4% 27.9px, 63.49% 19px, 71.64% 24.5px, 78.9% 22.8px, 86.29% 26.6px, 94.62% 22.9px, 100.1% 27px, 1.99% 33.2px, 1.97% 29.2px, 6.24% 34.4px, 6.08% 29.1px, 10.33% 26.3px, 10.13% 31.8px, 16.53% 21.1px, 16.35% 24px, 20.67% 30.3px, 20.46% 36.7px, 25.69% 30.7px, 25.51% 33.9px, 30.61% 19.7px, 30.56% 21.9px, 35.22% 17px, 35.23% 11.3px, 39.44% 36.2px, 39.36% 40.1px, 45.47% 22px, 45.37% 18px, 46.54% 20.7px, 46.44% 16.2px, 51.74% 30.1px, 51.49% 33.5px, 56.32% 31.1px, 56.22% 26.4px, 60.52% 17.2px, 60.55% 12.9px, 65.89% 19.5px, 66.13% 15.3px, 71.23% 26.4px, 71.37% 21.8px, 76.73% 21.2px, 76.94% 15.8px, 81.71% 25.6px, 81.8% 20.9px, 87.33% 22.1px, 87.22% 18.1px, 92.04% 24.9px, 91.97% 28.4px, 93.22% 26.9px, 93.22% 29.2px, 98.34% 29.7px, 98.53% 25.3px !important;
}

#outer #main.dashboard.readings-index > h2.heading:before,
#outer #main.dashboard.readings-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.9px at 46.45% 42.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.7px at 45.39% 44.2px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.9px at 81.65% 47.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at 35.31% 38.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.7px at left 2.17% bottom 52.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 25.63% bottom 47.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.5px at left 51.48% bottom 47.4px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4px at 56.19% 53px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.7px at 87.07% 44.4px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.7px at 60.5% 39.2px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.8px at left 10.31% bottom 49.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at 76.8% 42.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.8px at 66.06% 41.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.6px at left 91.8% bottom 53.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.2px at left 93% bottom 52px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.5px at left 39.4% bottom 41.8px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.8px at 98.32% 51.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at 16.53% 51px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 6.31% bottom 52.1px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.2px at left 20.61% bottom 44.5px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at 30.64% 48.1px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at 71.27% 48.3px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 100%, 0 0, 0 0 !important;
}

#outer #main.dashboard.readings-index > h2.heading:hover:before,
#outer #main.dashboard.readings-index .primary.header h2.heading:hover:before {
  background-size: 100% 816.4px, 100% 701.1px, 100% 515.9px, 100% 337.8px, 100% 354.6px, 100% 283.1px, 100% 253.8px, 100% 233.7px, 100% 169.8px, 100% 132.3px, 100% 146.5px, 100% 113.5px, 100% 97.8px, 100% 111.8px, 100% 101.6px, 100% 77.2px, 100% 86.1px, 100% 80px, 100% 76px, 100% 62.7px, 100% 61.8px, 100% 57px !important;
}

#outer #main.dashboard.subscriptions-index > h2.heading:after,
#outer #main.dashboard.subscriptions-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 151.51% 151.4px at 49.88% 152.4px, transparent 99.17%, #555 99.57%, #555 100.43%, transparent 100.83%),
    radial-gradient(ellipse 131.91% 160.6px at 43.59% -144.7px, transparent 99.22%, #555 99.6%, #555 100.4%, transparent 100.78%),
    radial-gradient(ellipse 104.01% 60.6px at 45.55% 61.6px, transparent 97.94%, #555 98.93%, #555 101.07%, transparent 102.06%),
    radial-gradient(ellipse 96.19% 95.3px at 49.78% -80.9px, transparent 98.69%, #555 99.32%, #555 100.68%, transparent 101.31%),
    radial-gradient(ellipse 89.27% 86.7px at 46.7% 87.7px, transparent 98.56%, #555 99.25%, #555 100.75%, transparent 101.44%),
    radial-gradient(ellipse 83.18% 69.2px at 49.91% -55px, transparent 98.19%, #555 99.06%, #555 100.94%, transparent 101.81%),
    radial-gradient(ellipse 83.36% 83.1px at 50% 84.1px, transparent 98.5%, #555 99.22%, #555 100.78%, transparent 101.5%),
    radial-gradient(ellipse 84.62% 75.4px at 50.86% -60px, transparent 98.34%, #555 99.14%, #555 100.86%, transparent 101.66%),
    radial-gradient(ellipse 84.94% 90.5px at 49.14% 91.5px, transparent 98.62%, #555 99.28%, #555 100.72%, transparent 101.38%),
    radial-gradient(ellipse 83.59% 96.7px at 50% -77.2px, transparent 98.71%, #555 99.33%, #555 100.67%, transparent 101.29%),
    radial-gradient(ellipse 83.66% 101.1px at 50% 102.1px, transparent 98.76%, #555 99.36%, #555 100.64%, transparent 101.24%),
    radial-gradient(ellipse 277.91% 90.6px at 166.42% -72.3px, transparent 98.62%, #555 99.28%, #555 100.72%, transparent 101.38%),
    linear-gradient(to bottom left, transparent 14.6%, #555 33.9%, #555 66.1%, transparent 85.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 25.9%, #555 39%, #555 61%, transparent 74.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -15.2%, #555 20.4%, #555 79.6%, transparent 115.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 13.9%, #555 33.6%, #555 66.4%, transparent 86.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 9.7%, #555 31.7%, #555 68.3%, transparent 90.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -8.2%, #555 23.6%, #555 76.4%, transparent 108.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 31.7%, #555 41.7%, #555 58.3%, transparent 68.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 14.5%, #555 33.9%, #555 66.1%, transparent 85.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -1.1%, #555 26.8%, #555 73.2%, transparent 101.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -45.6%, #555 6.5%, #555 93.5%, transparent 145.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 21.9%, #555 37.2%, #555 62.8%, transparent 78.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -23.2%, #555 16.7%, #555 83.3%, transparent 123.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 0.4%, #555 27.5%, #555 72.5%, transparent 99.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 31%, #555 41.4%, #555 58.6%, transparent 69%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 18.1%, #555 35.5%, #555 64.5%, transparent 81.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -21.8%, #555 17.4%, #555 82.6%, transparent 121.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 26.9%, #555 39.5%, #555 60.5%, transparent 73.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 9.08% 10.2px, 11.07% 17px, 5.3% 10.4px, 9.01% 15.4px, 8.83% 18.4px, 7.57% 15.2px, 9.07% 17.9px, 8.1% 16.4px, 9.69% 19.3px, 10.51% 20.5px, 10.99% 21.3px, 2.96% 19.3px, 1.7px 3.6px, 5.9px 5.9px, 1px 3.6px, 5.8px 5.8px, 2.6px 4.9px, 5.7px 5.7px, 0.9px 4.5px, 5.2px 5.2px, 1.6px 5.1px, 6px 6px, 1.5px 3.5px, 4.2px 4.2px, 1px 6.5px, 6px 6px, 3.9px 4.8px, 4.9px 4.9px, 1.6px 6.1px, 5.9px 5.9px, 1px 6.8px, 5.1px 5.1px, 1.1px 5.7px, 5.9px 5.9px, 0.6px 6.7px, 5.4px 5.4px, 2.2px 4.5px, 5.1px 5.1px, 0.8px 4.3px, 5.7px 5.7px, 1.1px 4.5px, 4.6px 4.6px, 3.9px 4.4px, 5.1px 5.1px, 1px 3.5px, 5px 5px, 2px 3.5px, 4.9px 4.9px, 1px 3px, 4.7px 4.7px, 1px 5.8px, 4.8px 4.8px, 0.8px 2.6px, 5.3px 5.3px, 2.6px 6.4px, 4.7px 4.7px !important;
  background-position: -0.1% 19.8px, 9.91% 21.7px, 20.8% 16.1px, 27.27% 24.2px, 36.9% 12px, 45.75% 28.3px, 54.63% 12.4px, 63.72% 28.3px, 73.61% 13.4px, 84.92% 30.7px, 96.98% 11.3px, 100.09% 30.7px, 1.97% 23.3px, 1.96% 26.2px, 6.93% 19.8px, 6.74% 14.5px, 11.72% 31.3px, 11.83% 26.3px, 12.59% 37.3px, 12.36% 41.3px, 13.6% 32.6px, 13.59% 27.1px, 18.4% 29px, 18.45% 31.9px, 22.32% 17.1px, 22.11% 23.2px, 26.25% 33.5px, 25.94% 37.5px, 31.46% 35.7px, 31.52% 41.3px, 36.51% 7.2px, 36.46% 2.5px, 41.48% 23.6px, 41.35% 28.9px, 47.42% 34.2px, 47.45% 29.2px, 51.9% 12.5px, 51.72% 8.1px, 55.87% 11px, 55.97% 5.8px, 61.89% 38.6px, 62.03% 34.5px, 67.62% 18.7px, 67.33% 14.5px, 72.33% 15.2px, 72.37% 18.3px, 77.62% 37.3px, 77.87% 33px, 82.02% 46.8px, 82.16% 42.4px, 88.36% 19.9px, 88.5% 25.4px, 92.57% 12.6px, 92.85% 14.7px, 98.71% 41.1px, 98.62% 47px !important;
}

#outer #main.dashboard.subscriptions-index > h2.heading:before,
#outer #main.dashboard.subscriptions-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.8px at left 77.75% bottom 48.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.2px at 55.94% 32.6px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.4px at 22.27% 50.2px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.9px at 51.71% 34.6px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.8px at 88.34% 51.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.3px at 12.03% 53.2px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.4px at left 31.62% bottom 39.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at left 41.4% bottom 52.2px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4px at left 12.54% bottom 40px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.4px at left 13.79% bottom 53.9px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at 2.22% 53.2px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.5px at left 18.58% bottom 50px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.9px at 36.52% 29.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.8px at left 82.02% bottom 39.2px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.1px at 92.64% 41.3px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4px at 67.25% 41.1px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.3px at 6.97% 41.3px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at 72.27% 44.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.7px at left 61.98% bottom 47.2px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 47.46% bottom 52.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.7px at left 98.41% bottom 34.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.8px at left 26.05% bottom 44.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.subscriptions-index > h2.heading:hover:before,
#outer #main.dashboard.subscriptions-index .primary.header h2.heading:hover:before {
  background-size: 100% 935.8px, 100% 455.8px, 100% 509.4px, 100% 299px, 100% 340.2px, 100% 328.4px, 100% 199.7px, 100% 216.8px, 100% 152.8px, 100% 187.1px, 100% 153.2px, 100% 135.4px, 100% 72.3px, 100% 87.5px, 100% 87.2px, 100% 75px, 100% 70.1px, 100% 71.1px, 100% 68px, 100% 72px, 100% 45.3px, 100% 53.6px !important;
}

#outer #main.dashboard.challenge_signups-index > h2.heading:after,
#outer #main.dashboard.challenge_signups-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 164.67% 99.7px at 40.59% 100.7px, transparent 98.75%, #555 99.35%, #555 100.65%, transparent 101.25%),
    radial-gradient(ellipse 126.86% 72.8px at 46.24% -65.4px, transparent 98.28%, #555 99.11%, #555 100.89%, transparent 101.72%),
    radial-gradient(ellipse 112.73% 76.1px at 47.71% 77.1px, transparent 98.36%, #555 99.15%, #555 100.85%, transparent 101.64%),
    radial-gradient(ellipse 94.18% 86.1px at 43.55% -68.6px, transparent 98.55%, #555 99.24%, #555 100.76%, transparent 101.45%),
    radial-gradient(ellipse 85.18% 57.1px at 51.56% 58.1px, transparent 97.81%, #555 98.86%, #555 101.14%, transparent 102.19%),
    radial-gradient(ellipse 100.06% 59.5px at 56.84% -48.6px, transparent 97.9%, #555 98.91%, #555 101.09%, transparent 102.1%),
    radial-gradient(ellipse 100.2% 58.7px at 43.25% 59.7px, transparent 97.87%, #555 98.89%, #555 101.11%, transparent 102.13%),
    radial-gradient(ellipse 84.58% 44.2px at 48.38% -34.8px, transparent 97.18%, #555 98.53%, #555 101.47%, transparent 102.82%),
    radial-gradient(ellipse 82% 45.5px at 50% 46.5px, transparent 97.25%, #555 98.57%, #555 101.43%, transparent 102.75%),
    radial-gradient(ellipse 83.6% 97.3px at 50% -77.7px, transparent 98.71%, #555 99.33%, #555 100.67%, transparent 101.29%),
    radial-gradient(ellipse 85.37% 93.7px at 51.09% 94.7px, transparent 98.67%, #555 99.31%, #555 100.69%, transparent 101.33%),
    radial-gradient(ellipse 88.25% 102.3px at 50.49% -83.6px, transparent 98.78%, #555 99.36%, #555 100.64%, transparent 101.22%),
    radial-gradient(ellipse 87.15% 90.3px at 49.01% 91.3px, transparent 98.62%, #555 99.28%, #555 100.72%, transparent 101.38%),
    radial-gradient(ellipse 83.21% 50px at 49.43% -39.5px, transparent 97.5%, #555 98.7%, #555 101.3%, transparent 102.5%),
    radial-gradient(ellipse 155.87% 85.1px at 93.45% 86.1px, transparent 98.53%, #555 99.24%, #555 100.76%, transparent 101.47%),
    linear-gradient(to bottom left, transparent 25.2%, #555 38.7%, #555 61.3%, transparent 74.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -24%, #555 16.4%, #555 83.6%, transparent 124%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 6.1%, #555 30%, #555 70%, transparent 93.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -54.2%, #555 2.7%, #555 97.3%, transparent 154.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 27.1%, #555 39.6%, #555 60.4%, transparent 72.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -41.6%, #555 8.4%, #555 91.6%, transparent 141.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 26.6%, #555 39.3%, #555 60.7%, transparent 73.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 23.2%, #555 37.8%, #555 62.2%, transparent 76.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 30.6%, #555 41.2%, #555 58.8%, transparent 69.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -6.3%, #555 24.4%, #555 75.6%, transparent 106.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 18.1%, #555 35.5%, #555 64.5%, transparent 81.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 18.8%, #555 35.8%, #555 64.2%, transparent 81.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 17%, #555 35%, #555 65%, transparent 83%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 1.8%, #555 28.1%, #555 71.9%, transparent 98.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 34.3%, #555 42.9%, #555 57.1%, transparent 65.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 17.4%, #555 35.2%, #555 64.8%, transparent 82.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 5.51% 8.3px, 5.22% 8.4px, 6.13% 10.2px, 8.31% 18.4px, 6.09% 12.9px, 5.4% 11.8px, 5.33% 11.7px, 4.76% 10.5px, 5.04% 10.7px, 10.58% 20.6px, 9.98% 19.9px, 10.54% 19.7px, 9.42% 18.4px, 5.47% 11.6px, 4.96% 18.2px, 2.4px 5.9px, 5.7px 5.7px, 0.8px 4.9px, 4.7px 4.7px, 1.6px 2.1px, 5.4px 5.4px, 1px 6.5px, 5.4px 5.4px, 1px 5.1px, 5.5px 5.5px, 0.5px 4.5px, 4.3px 4.3px, 2.9px 4.4px, 4.7px 4.7px, 1px 6.1px, 6px 6px, 0.6px 2.9px, 4.9px 4.9px, 2.5px 6.5px, 6.1px 6.1px, 2.3px 4.3px, 5.9px 5.9px, 1px 4.4px, 5.4px 5.4px, 3.7px 4.5px, 5.5px 5.5px, 1px 2.7px, 4.3px 4.3px, 2.2px 2.8px, 5.4px 5.4px, 1.8px 6.6px, 5.4px 5.4px, 2.7px 2.1px, 5.9px 5.9px, 1.2px 4.7px, 5.9px 5.9px, 5px 4.9px, 5.2px 5.2px, 2.8px 2.1px, 6.1px 6.1px !important;
  background-position: -0.1% 28.9px, 5.52% 33.5px, 10.94% 26.8px, 17.69% 27.7px, 25.93% 16.8px, 31.99% 26.3px, 37.47% 25.5px, 42.65% 34px, 47.6% 25.3px, 55.98% 34px, 67.15% 16.1px, 78.53% 32.3px, 88.99% 18.1px, 95.04% 34px, 100.1% 17.7px, 1.37% 30.3px, 1.41% 35.6px, 5.72% 32.8px, 5.63% 28.5px, 11.15% 31.2px, 11.21% 32.4px, 17.39% 41px, 17.25% 47px, 21.59% 37.8px, 21.48% 32.7px, 26.81% 18.3px, 26.78% 22.4px, 30.49% 29.4px, 30.23% 33.2px, 36.33% 22.5px, 36.24% 16.9px, 42.28% 42.9px, 42.18% 45.4px, 47.2% 20px, 46.99% 14.5px, 51.59% 44.9px, 51.38% 48.5px, 56.3% 48.6px, 56.31% 43.5px, 62.2% 19.6px, 61.92% 15px, 63.55% 16.9px, 63.48% 13.1px, 69.79% 29.9px, 69.62% 31.9px, 75.2% 44.3px, 75.43% 39.4px, 80.88% 30.3px, 80.67% 25.8px, 85.23% 19.1px, 85.5% 23.4px, 89.52% 32.8px, 89.15% 36.6px, 95.75% 28.9px, 95.57% 24.3px !important;
}

#outer #main.dashboard.challenge_signups-index > h2.heading:before,
#outer #main.dashboard.challenge_signups-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.7px at left 30.31% bottom 48.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 75.3% bottom 41.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.9px at left 42.22% bottom 36.1px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.4px at 80.5% 52.7px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.1px at left 56.28% bottom 37.8px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.1px at left 11.4% bottom 48.9px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.5px at 47.01% 41.5px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4.3px at 85.31% 50.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.1px at left 69.52% bottom 49.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.5px at 63.43% 39.3px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4.3px at left 51.37% bottom 32.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.4px at 36.31% 43.9px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 21.63% bottom 48.5px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.2px at left 1.66% bottom 45.5px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.1px at 61.86% 41.8px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.7px at left 5.81% bottom 53.1px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 17.41% bottom 34.3px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.4px at 95.32% 51.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.5px at 26.87% 48.5px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4px at left 88.96% bottom 44.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 100% !important;
}

#outer #main.dashboard.challenge_signups-index > h2.heading:hover:before,
#outer #main.dashboard.challenge_signups-index .primary.header h2.heading:hover:before {
  background-size: 100% 900.7px, 100% 511px, 100% 374px, 100% 411.3px, 100% 259px, 100% 248.7px, 100% 193.8px, 100% 198.8px, 100% 159.8px, 100% 119.7px, 100% 91px, 100% 107.3px, 100% 105.9px, 100% 89.9px, 100% 78.4px, 100% 87.6px, 100% 54.4px, 100% 73.8px, 100% 60.8px, 100% 54.5px !important;
}

#outer #main.dashboard.challenge_assignments-index > h2.heading:after,
#outer #main.dashboard.challenge_assignments-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 202.66% 118.2px at 56.15% -112.9px, transparent 98.94%, #555 99.45%, #555 100.55%, transparent 101.06%),
    radial-gradient(ellipse 188.05% 192.2px at 40.08% 193.2px, transparent 99.35%, #555 99.66%, #555 100.34%, transparent 100.65%),
    radial-gradient(ellipse 127.1% 118px at 40.92% -104px, transparent 98.94%, #555 99.45%, #555 100.55%, transparent 101.06%),
    radial-gradient(ellipse 115.35% 107.1px at 53.72% 108.1px, transparent 98.83%, #555 99.39%, #555 100.61%, transparent 101.17%),
    radial-gradient(ellipse 138.96% 168.9px at 55.28% -154.4px, transparent 99.26%, #555 99.62%, #555 100.38%, transparent 100.74%),
    radial-gradient(ellipse 126.51% 109.6px at 41.12% 110.6px, transparent 98.86%, #555 99.41%, #555 100.59%, transparent 101.14%),
    radial-gradient(ellipse 127.95% 106.3px at 59.59% -93.6px, transparent 98.82%, #555 99.39%, #555 100.61%, transparent 101.18%),
    radial-gradient(ellipse 190.77% 202.5px at 59.39% 203.5px, transparent 99.38%, #555 99.68%, #555 100.32%, transparent 100.62%),
    radial-gradient(ellipse 195.43% 204.9px at 41.59% -194.8px, transparent 99.39%, #555 99.68%, #555 100.32%, transparent 100.61%),
    radial-gradient(ellipse 146.28% 164px at 43.9% 165px, transparent 99.24%, #555 99.6%, #555 100.4%, transparent 100.76%),
    radial-gradient(ellipse 113.18% 70.5px at 44.32% -60.9px, transparent 98.23%, #555 99.08%, #555 100.92%, transparent 101.77%),
    radial-gradient(ellipse 115.85% 115px at 56.36% 116px, transparent 98.91%, #555 99.43%, #555 100.57%, transparent 101.09%),
    radial-gradient(ellipse 2419.79% 93.7px at 916.29% -86.1px, transparent 98.67%, #555 99.31%, #555 100.69%, transparent 101.33%),
    linear-gradient(to bottom right, transparent 6.4%, #555 30.2%, #555 69.8%, transparent 93.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -38.5%, #555 9.8%, #555 90.2%, transparent 138.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 30.4%, #555 41.1%, #555 58.9%, transparent 69.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 22.9%, #555 37.7%, #555 62.3%, transparent 77.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 31.6%, #555 41.6%, #555 58.4%, transparent 68.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 17.4%, #555 35.2%, #555 64.8%, transparent 82.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -10%, #555 22.7%, #555 77.3%, transparent 110%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -29.7%, #555 13.8%, #555 86.2%, transparent 129.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 16.8%, #555 34.9%, #555 65.1%, transparent 83.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 22.6%, #555 37.5%, #555 62.5%, transparent 77.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 11%, #555 32.3%, #555 67.7%, transparent 89%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 5.6%, #555 29.8%, #555 70.2%, transparent 94.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 7.5%, #555 30.7%, #555 69.3%, transparent 92.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 3.9%, #555 29%, #555 71%, transparent 96.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -32.7%, #555 12.4%, #555 87.6%, transparent 132.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 20.4%, #555 36.6%, #555 63.4%, transparent 79.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -25.4%, #555 15.7%, #555 84.3%, transparent 125.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 0.5%, #555 27.5%, #555 72.5%, transparent 99.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 5.3% 6.3px, 9.29% 11.7px, 8.44% 15px, 8.44% 13.8px, 11.05% 15.5px, 7.88% 14.1px, 7.55% 13.7px, 9.65% 11.7px, 9.53% 11.1px, 10.19% 14.1px, 5.66% 10.6px, 9.03% 16px, 0.35% 8.6px, 1.4px 3.2px, 5.2px 5.2px, 0.6px 4.2px, 5.9px 5.9px, 3.2px 5.8px, 5.2px 5.2px, 1px 5.3px, 5.8px 5.8px, 2.2px 5.7px, 4.7px 4.7px, 3.5px 5.6px, 4.9px 4.9px, 1.7px 6.7px, 4.9px 4.9px, 1px 2.7px, 4.6px 4.6px, 0.7px 2.6px, 4.5px 4.5px, 1.7px 5.7px, 5.2px 5.2px, 2.3px 4.3px, 5.3px 5.3px, 1.5px 5px, 4.3px 4.3px, 1.3px 6.3px, 4.5px 4.5px, 1.3px 5.8px, 5.6px 5.6px, 1.2px 5.4px, 5px 5px, 0.7px 6.2px, 4.6px 4.6px, 2.2px 3.4px, 5px 5px, 1px 6.5px, 5.5px 5.5px, 1px 6.2px, 6px 6px, 1px 4.9px, 5.9px 5.9px, 0.8px 3.1px, 5.6px 5.6px, 1.2px 3.3px, 6px 6px !important;
  background-position: -0.1% 29.1px, 5.55% 26.7px, 15.44% 29.3px, 24.46% 17.5px, 34.46% 26.1px, 45.07% 25.3px, 53.24% 37.4px, 62.63% 34.3px, 73.02% 34.1px, 83.96% 26.9px, 90.54% 35.6px, 99.91% 21.7px, 100.09% 29.7px, 1.73% 30.5px, 1.7% 25.9px, 7.42% 28.3px, 7.27% 32px, 11.26% 23.8px, 11.43% 19.2px, 12.38% 31.9px, 12.23% 36.8px, 16.17% 36.5px, 16.25% 32.3px, 21.38% 36px, 21.61% 40.9px, 27.21% 11.9px, 27.27% 7.4px, 31.4% 30.2px, 31.24% 32.4px, 36.4% 37.9px, 36.28% 33.9px, 42.24% 30.1px, 42.35% 35.3px, 46.03% 22.8px, 46.22% 18.1px, 50.58% 39.1px, 50.7% 35.2px, 55.51% 42.1px, 55.62% 38px, 59.91% 31.3px, 60.06% 26.2px, 65.7% 38.8px, 65.66% 43.7px, 71.38% 37.4px, 71.41% 33.2px, 76.3% 29.2px, 76.16% 25px, 80.06% 27.9px, 80.21% 34px, 84.18% 34.7px, 84.36% 40.5px, 90.33% 35.2px, 90.48% 29.7px, 96.18% 22.7px, 96.47% 25.3px, 97.24% 20.1px, 97.59% 14.6px !important;
}

#outer #main.dashboard.challenge_assignments-index > h2.heading:before,
#outer #main.dashboard.challenge_assignments-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.8px at 27.37% 33.9px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at left 55.6% bottom 43.7px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.7px at left 31.31% bottom 49.3px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.6px at left 50.7% bottom 46.6px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.1px at 46.23% 44.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.4px at left 84.17% bottom 40.5px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.4px at left 90.27% bottom 51.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.4px at left 7.5% bottom 49px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.9px at left 65.59% bottom 37.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4px at 1.93% 52.5px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 4.3px at left 12.43% bottom 44.3px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4px at left 42.38% bottom 46.1px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.6px at left 36.33% bottom 47.9px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.7px at left 71.32% bottom 48.5px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.2px at 60.01% 52.9px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.2px at left 80.06% bottom 47.3px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.4px at 97.32% 41.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 3.9px at 76.04% 51.5px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4px at 11.61% 45.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.7px at left 16.4% bottom 49.3px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.2px at 96.23% 52.1px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.8px at left 21.73% bottom 40.6px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 0, 0 100% !important;
}

#outer #main.dashboard.challenge_assignments-index > h2.heading:hover:before,
#outer #main.dashboard.challenge_assignments-index .primary.header h2.heading:hover:before {
  background-size: 100% 737.1px, 100% 639.3px, 100% 489px, 100% 421.5px, 100% 298.6px, 100% 254.4px, 100% 258px, 100% 203.5px, 100% 152.1px, 100% 179.7px, 100% 133.5px, 100% 122.7px, 100% 110.1px, 100% 108.7px, 100% 103.1px, 100% 85.7px, 100% 71.5px, 100% 79.7px, 100% 66.9px, 100% 65.4px, 100% 65.4px, 100% 50.5px !important;
}

#outer #main.dashboard.challenge_claims-index > h2.heading:after,
#outer #main.dashboard.challenge_claims-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 100.87% 62.1px at 51.76% -52.9px, transparent 97.99%, #555 98.95%, #555 101.05%, transparent 102.01%),
    radial-gradient(ellipse 107.79% 89.2px at 51.02% 90.2px, transparent 98.6%, #555 99.27%, #555 100.73%, transparent 101.4%),
    radial-gradient(ellipse 122.81% 107.9px at 55.57% -95.8px, transparent 98.84%, #555 99.4%, #555 100.6%, transparent 101.16%),
    radial-gradient(ellipse 151.13% 119.1px at 54.55% 120.1px, transparent 98.95%, #555 99.45%, #555 100.55%, transparent 101.05%),
    radial-gradient(ellipse 178.13% 145.2px at 53.3% -137.9px, transparent 99.14%, #555 99.55%, #555 100.45%, transparent 100.86%),
    radial-gradient(ellipse 156.66% 154.5px at 41% 155.5px, transparent 99.19%, #555 99.58%, #555 100.42%, transparent 100.81%),
    radial-gradient(ellipse 138.99% 157.4px at 52.33% -145.3px, transparent 99.21%, #555 99.59%, #555 100.41%, transparent 100.79%),
    radial-gradient(ellipse 180.11% 187.2px at 61.59% 188.2px, transparent 99.33%, #555 99.65%, #555 100.35%, transparent 100.67%),
    radial-gradient(ellipse 217.17% 196.3px at 46.26% -189.4px, transparent 99.36%, #555 99.67%, #555 100.33%, transparent 100.64%),
    radial-gradient(ellipse 190.1% 209.2px at 46.98% 210.2px, transparent 99.4%, #555 99.69%, #555 100.31%, transparent 100.6%),
    radial-gradient(ellipse 145.41% 110.1px at 41.18% -100.1px, transparent 98.86%, #555 99.41%, #555 100.59%, transparent 101.14%),
    radial-gradient(ellipse 117.3% 139.8px at 47.22% 140.8px, transparent 99.11%, #555 99.54%, #555 100.46%, transparent 100.89%),
    radial-gradient(ellipse 475.54% 105.7px at 215.04% -93.8px, transparent 98.82%, #555 99.39%, #555 100.61%, transparent 101.18%),
    linear-gradient(to bottom left, transparent -3.5%, #555 25.7%, #555 74.3%, transparent 103.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -41.3%, #555 8.5%, #555 91.5%, transparent 141.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 11.5%, #555 32.5%, #555 67.5%, transparent 88.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -45%, #555 6.8%, #555 93.2%, transparent 145%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -42.1%, #555 8.2%, #555 91.8%, transparent 142.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -34.4%, #555 11.6%, #555 88.4%, transparent 134.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 29%, #555 40.5%, #555 59.5%, transparent 71%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -7.7%, #555 23.8%, #555 76.2%, transparent 107.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -37.2%, #555 10.3%, #555 89.7%, transparent 137.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 20.4%, #555 36.5%, #555 63.5%, transparent 79.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 18.8%, #555 35.8%, #555 64.2%, transparent 81.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -14.4%, #555 20.7%, #555 79.3%, transparent 114.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 2.1%, #555 28.2%, #555 71.8%, transparent 97.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -3.8%, #555 25.5%, #555 74.5%, transparent 103.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 23.4%, #555 37.9%, #555 62.1%, transparent 76.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 5.59% 10.2px, 7.53% 12.1px, 7.99% 13.2px, 7.17% 9.6px, 7.41% 8.3px, 8.97% 13px, 10.3% 13.2px, 9.45% 12.9px, 8.22% 7.9px, 10% 10px, 6.88% 11px, 10.84% 16.5px, 2.02% 12.9px, 1px 6.5px, 6.1px 6.1px, 1px 4.9px, 5.3px 5.3px, 0.6px 3.3px, 6px 6px, 1.7px 2.5px, 5.4px 5.4px, 0.6px 2.6px, 5.5px 5.5px, 0.6px 5.6px, 4.4px 4.4px, 0.7px 4.6px, 4.8px 4.8px, 3px 5.7px, 6px 6px, 1px 4.5px, 5px 5px, 1px 5.4px, 5.1px 5.1px, 0.6px 5px, 5.5px 5.5px, 2px 4.6px, 5.7px 5.7px, 1.9px 4.5px, 5.8px 5.8px, 0.9px 3.2px, 5.2px 5.2px, 1px 4.8px, 4.6px 4.6px, 1.2px 5.9px, 4.4px 4.4px, 1.1px 2.5px, 5.5px 5.5px, 1px 3.3px, 4.5px 4.5px, 1px 3px, 5.3px 5.3px, 1px 2.6px, 4.4px 4.4px, 1px 4.1px, 4.9px 4.9px, 2.3px 4.5px, 4.8px 4.8px !important;
  background-position: -0.1% 25.6px, 5.76% 16.7px, 13.77% 26px, 22.06% 22.6px, 29.66% 27.8px, 38.11% 24.2px, 48.46% 35.2px, 59.18% 26.2px, 68.48% 28.7px, 78.77% 22.5px, 86.68% 25.8px, 98.04% 14.4px, 100.09% 28.8px, 1.86% 34px, 1.72% 40px, 2.92% 29.9px, 2.7% 25px, 7.7% 19.2px, 7.56% 22px, 13.48% 31.1px, 13.16% 32.8px, 18.2% 34.8px, 17.98% 29.8px, 22.6% 25.2px, 22.55% 30.4px, 26.46% 25.7px, 26.42% 29.9px, 32.81% 34.4px, 33.01% 39.3px, 38.65% 20.8px, 38.52% 16.2px, 44.27% 39.1px, 44.24% 44.1px, 45.21% 37.3px, 45.13% 32.2px, 49.72% 47.1px, 49.9% 51px, 53.83% 32.7px, 53.67% 27.5px, 55.18% 33.2px, 55.29% 36px, 60.01% 27.3px, 60.01% 31.8px, 64.27% 27.8px, 64.4% 23.8px, 69.29% 33.6px, 69.5% 35.4px, 74.16% 20.8px, 74.22% 16.7px, 79.56% 25.1px, 79.63% 20.2px, 83.78% 35.7px, 83.85% 37.9px, 89.59% 19.2px, 89.7% 22.9px, 94.14% 11.8px, 94.43% 7.6px !important;
}

#outer #main.dashboard.challenge_claims-index > h2.heading:before,
#outer #main.dashboard.challenge_claims-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 4.1px at left 45.16% bottom 49.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.4px at 7.79% 49px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4px at left 44.27% bottom 37.3px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.6px at left 83.72% bottom 43.9px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.6px at left 22.66% bottom 51.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.1px at left 18.14% bottom 51.4px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.5px at left 1.99% bottom 40.9px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.7px at 74.12% 43px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.9px at 89.52% 49.4px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at left 13.34% bottom 48.5px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.1px at 2.93% 51.7px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4px at left 55.26% bottom 45.4px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.8px at left 26.53% bottom 51.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.8px at 94.24% 34px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.4px at left 33.11% bottom 41.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.2px at left 49.9% bottom 30.1px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at 64.34% 50px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.3px at left 53.65% bottom 53.6px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4px at 79.49% 46.9px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.7px at left 59.97% bottom 49.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.2px at left 69.41% bottom 45.8px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.9px at 38.58% 42.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 0, 0 100%, 0 100%, 0 0 !important;
}

#outer #main.dashboard.challenge_claims-index > h2.heading:hover:before,
#outer #main.dashboard.challenge_claims-index .primary.header h2.heading:hover:before {
  background-size: 100% 999px, 100% 688.3px, 100% 371.4px, 100% 354.6px, 100% 380.7px, 100% 282px, 100% 203.9px, 100% 179.1px, 100% 186.7px, 100% 153.4px, 100% 159px, 100% 124.6px, 100% 125.4px, 100% 77.8px, 100% 83.4px, 100% 57.3px, 100% 82.9px, 100% 86.8px, 100% 67.9px, 100% 68.8px, 100% 58.2px, 100% 51.4px !important;
}

#outer #main.dashboard.gifts-index > h2.heading:after,
#outer #main.dashboard.gifts-index .primary.header h2.heading:after {
  background-image: radial-gradient(ellipse 161.31% 191.7px at 44.42% -179.4px, transparent 99.35%, #555 99.66%, #555 100.34%, transparent 100.65%),
    radial-gradient(ellipse 124.62% 95.3px at 43.59% 96.3px, transparent 98.69%, #555 99.32%, #555 100.68%, transparent 101.31%),
    radial-gradient(ellipse 116.5% 112.8px at 52.55% -100.2px, transparent 98.89%, #555 99.42%, #555 100.58%, transparent 101.11%),
    radial-gradient(ellipse 121.57% 142.6px at 49.29% 143.6px, transparent 99.12%, #555 99.54%, #555 100.46%, transparent 100.88%),
    radial-gradient(ellipse 133.41% 159.7px at 55.54% -144.7px, transparent 99.22%, #555 99.59%, #555 100.41%, transparent 100.78%),
    radial-gradient(ellipse 168.03% 194.6px at 55.8% 195.6px, transparent 99.36%, #555 99.67%, #555 100.33%, transparent 100.64%),
    radial-gradient(ellipse 209.68% 179.8px at 55.24% -172.7px, transparent 99.3%, #555 99.64%, #555 100.36%, transparent 100.7%),
    radial-gradient(ellipse 231.62% 125.6px at 50% 126.6px, transparent 99%, #555 99.48%, #555 100.52%, transparent 101%),
    radial-gradient(ellipse 195.95% 224px at 41.62% -213.1px, transparent 99.44%, #555 99.71%, #555 100.29%, transparent 100.56%),
    radial-gradient(ellipse 192.56% 234.3px at 57.34% 235.3px, transparent 99.47%, #555 99.72%, #555 100.28%, transparent 100.53%),
    radial-gradient(ellipse 240.09% 242.5px at 53.16% -235.7px, transparent 99.48%, #555 99.73%, #555 100.27%, transparent 100.52%),
    linear-gradient(to bottom right, transparent 18.3%, #555 35.6%, #555 64.4%, transparent 81.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -55.7%, #555 2%, #555 98%, transparent 155.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -0.7%, #555 26.9%, #555 73.1%, transparent 100.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 29.9%, #555 40.9%, #555 59.1%, transparent 70.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 6.8%, #555 30.4%, #555 69.6%, transparent 93.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 13.5%, #555 33.4%, #555 66.6%, transparent 86.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -0.8%, #555 26.9%, #555 73.1%, transparent 100.8%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -60.1%, #555 -0.1%, #555 100.1%, transparent 160.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 28.7%, #555 40.3%, #555 59.7%, transparent 71.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 20.9%, #555 36.8%, #555 63.2%, transparent 79.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 19.1%, #555 36%, #555 64%, transparent 80.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 20.6%, #555 36.6%, #555 63.4%, transparent 79.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 0.6%, #555 27.6%, #555 72.4%, transparent 99.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 30.3%, #555 41.1%, #555 58.9%, transparent 69.7%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 15.7%, #555 34.4%, #555 65.6%, transparent 84.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 1.4%, #555 27.9%, #555 72.1%, transparent 98.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -7.1%, #555 24%, #555 76%, transparent 107.1%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -22.3%, #555 17.1%, #555 82.9%, transparent 122.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 19.7%, #555 36.2%, #555 63.8%, transparent 80.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 10.81% 13.4px, 6.95% 11.8px, 8.81% 13.6px, 10.66% 14.5px, 10.88% 16px, 10.53% 12.7px, 7.8% 8.1px, 4.93% 4.7px, 10.39% 11.9px, 11.06% 12.3px, 9.18% 7.8px, 1.9px 4.1px, 4.8px 4.8px, 0.5px 2.9px, 4.4px 4.4px, 1.1px 5.3px, 6px 6px, 3.4px 4.7px, 5.8px 5.8px, 1.7px 1.9px, 6.1px 6.1px, 1px 5px, 6.1px 6.1px, 1.6px 4.7px, 5.4px 5.4px, 1.1px 4.3px, 5.3px 5.3px, 0.5px 5px, 5.5px 5.5px, 3px 5.1px, 5.4px 5.4px, 2.2px 3.6px, 4.9px 4.9px, 1.9px 6.4px, 4.8px 4.8px, 2px 4.8px, 5.8px 5.8px, 1.1px 5.4px, 5.2px 5.2px, 3.3px 5.4px, 5.1px 5.1px, 1.8px 3.8px, 4.6px 4.6px, 1.2px 6px, 4.7px 4.7px, 1px 3.5px, 4.3px 4.3px, 1px 6.3px, 5.5px 5.5px, 0.8px 3.9px, 5px 5px, 1px 6.1px, 5.8px 5.8px, 1px 4.7px, 4.3px 4.3px, 1px 4.4px, 4.8px 4.8px, 1.9px 5.8px, 5.3px 5.3px !important;
  background-position: -0.1% 22.1px, 11.32% 16.5px, 18.98% 26.3px, 29.02% 16.8px, 40.85% 29.3px, 52.65% 23.9px, 62.31% 30.5px, 68.44% 29.9px, 77.92% 27.7px, 89.98% 17.3px, 100.1% 22.9px, 0.94% 30.4px, 0.64% 33.9px, 5.96% 31.1px, 5.86% 27.2px, 6.95% 27.7px, 6.86% 22.1px, 11.36% 20.7px, 11.56% 24.5px, 17.62% 26.4px, 17.73% 21.4px, 21.78% 38.9px, 21.65% 43.5px, 22.7% 33.8px, 22.47% 29px, 27.74% 23px, 27.76% 26.8px, 32.35% 13.4px, 32.23% 8.3px, 33.63% 15.1px, 33.84% 10.4px, 37.98% 37.1px, 37.75% 40px, 42.22% 38px, 42.06% 33.7px, 46.85% 31.7px, 46.66% 26.5px, 53% 24.9px, 52.92% 29.8px, 58.9% 35px, 58.66% 39.7px, 63.81% 32.3px, 63.7% 28.3px, 69.48% 26.5px, 69.62% 22.3px, 73.36% 38.3px, 73.52% 41.4px, 79.5% 30.7px, 79.6% 36.6px, 83.91% 20px, 84.12% 23.4px, 88.71% 19.7px, 88.91% 25.4px, 89.64% 16.4px, 89.75% 12.5px, 90.79% 23.3px, 90.93% 27.3px, 95.06% 23.8px, 95.05% 19px !important;
}

#outer #main.dashboard.gifts-index > h2.heading:before,
#outer #main.dashboard.gifts-index .primary.header h2.heading:before {
  background-image: radial-gradient(circle 3.8px at left 0.86% bottom 47.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at left 63.64% bottom 53.5px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 3.5px at left 73.43% bottom 40.5px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4px at left 52.91% bottom 51.6px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 3px, transparent 3.8px),
    radial-gradient(circle 3.5px at 89.59% 38.6px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 4.5px at 17.91% 48.5px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.9px at 83.96% 49.9px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at 94.83% 45.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 4.3px at 46.68% 53.4px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at left 37.81% bottom 41.6px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.1px at left 22.6% bottom 52.3px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at left 42.1% bottom 47.9px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.3px at 11.77% 51.4px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.2px at 32.32% 35.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 4.5px at left 21.81% bottom 37.5px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4.1px at 27.87% 53.5px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.6px at 6.03% 53.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 4.4px at 7.09% 49.1px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.4px, transparent 4.2px),
    radial-gradient(circle 4.3px at 88.7% 52.3px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.1px at 33.92% 37.1px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.8px at 90.75% 53.7px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 3.7px at 69.54% 48.7px, #FFF8EA 0, #F9D39A 2.2px, #F2B96B 2.7px, transparent 3.5px),
    radial-gradient(circle 4.1px at left 79.46% bottom 44.7px, #FFF8EA 0, #F9D39A 2.5px, #F2B96B 3.1px, transparent 3.9px),
    radial-gradient(circle 3.9px at left 58.62% bottom 41.8px, #FFF8EA 0, #F9D39A 2.4px, #F2B96B 2.9px, transparent 3.7px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100% !important;
}

#outer #main.dashboard.gifts-index > h2.heading:hover:before,
#outer #main.dashboard.gifts-index .primary.header h2.heading:hover:before {
  background-size: 100% 852.3px, 100% 795.1px, 100% 417.9px, 100% 453.9px, 100% 316px, 100% 307.8px, 100% 259.1px, 100% 223.2px, 100% 216px, 100% 152.4px, 100% 175.2px, 100% 139.1px, 100% 141.1px, 100% 87.6px, 100% 88.6px, 100% 106.4px, 100% 101.9px, 100% 89.3px, 100% 83.7px, 100% 58.5px, 100% 75.9px, 100% 65.9px, 100% 57.8px, 100% 50.7px !important;
}

#outer #main #workskin div.preface.group > h2.title.heading {
  position: relative !important;
  padding: 98px 0 0 !important;
  text-shadow: none !important;
  color: #DDD5C2 !important;
  background-color: transparent !important;
  background-image: radial-gradient(ellipse 80px 130px at 2.81% 63.7px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 10.37% 52px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 20.07% 53.8px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 22.61% 37.8px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 28.98% 61.4px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 37.94% 67.2px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 39.86% 68px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 47.72% 54.7px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 58.32% 52px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 65.61% 76.2px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 76.04% 54.2px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 85.5% 50.2px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 94.87% 56.6px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 240, 0.8) 30%, rgba(255, 246, 230, 0.3) 62%, transparent 100%),
    linear-gradient(#E6DECB, #E6DECB) !important;
  background-size: 100% 100% !important;
  background-position: 0 0 !important;
  background-repeat: no-repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: #DDD5C2 !important;
  transition: -webkit-text-fill-color 1.2s ease !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:hover {
  -webkit-text-fill-color: transparent !important;
  transition: -webkit-text-fill-color 1.6s ease 0.2s !important;
}

#outer #main #workskin div.preface.group > h2.title.heading img {
  opacity: 0.7 !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:before,
#outer #main #workskin div.preface.group > h2.title.heading:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background-color: transparent !important;
  background-repeat: no-repeat !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:after {
  top: 24px !important;
  height: 60px !important;
  z-index: 0 !important;
  background-image: radial-gradient(ellipse 154.04% 121.7px at 51.6% -114px, transparent 98.97%, #555 99.47%, #555 100.53%, transparent 101.03%),
    radial-gradient(ellipse 133.17% 159.6px at 41.59% 160.6px, transparent 99.22%, #555 99.59%, #555 100.41%, transparent 100.78%),
    radial-gradient(ellipse 118.93% 115px at 52.45% -102.7px, transparent 98.91%, #555 99.43%, #555 100.57%, transparent 101.09%),
    radial-gradient(ellipse 131.75% 120.9px at 52.62% 121.9px, transparent 98.97%, #555 99.46%, #555 100.54%, transparent 101.03%),
    radial-gradient(ellipse 137.24% 119.8px at 49.37% -110.7px, transparent 98.96%, #555 99.46%, #555 100.54%, transparent 101.04%),
    radial-gradient(ellipse 136.32% 104.8px at 50.46% 105.8px, transparent 98.81%, #555 99.38%, #555 100.62%, transparent 101.19%),
    radial-gradient(ellipse 137.47% 73.1px at 50.53% -67.4px, transparent 98.29%, #555 99.11%, #555 100.89%, transparent 101.71%),
    radial-gradient(ellipse 389.57% 122.2px at 138.05% 123.2px, transparent 98.98%, #555 99.47%, #555 100.53%, transparent 101.02%),
    linear-gradient(to bottom right, transparent -13.5%, #555 21.1%, #555 78.9%, transparent 113.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -24.5%, #555 16.1%, #555 83.9%, transparent 124.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 16.7%, #555 34.9%, #555 65.1%, transparent 83.3%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -24%, #555 16.4%, #555 83.6%, transparent 124%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(#555, #555),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent -2.6%, #555 26.1%, #555 73.9%, transparent 102.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 25.1%, #555 38.7%, #555 61.3%, transparent 74.9%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 11.5%, #555 32.5%, #555 67.5%, transparent 88.5%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent 3%, #555 28.6%, #555 71.4%, transparent 97%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -3.6%, #555 25.6%, #555 74.4%, transparent 103.6%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom right, transparent 12.8%, #555 33.1%, #555 66.9%, transparent 87.2%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%),
    linear-gradient(to bottom left, transparent -45.4%, #555 6.7%, #555 93.3%, transparent 145.4%),
    radial-gradient(#4E4438, #423628 30%, #2E251A 62%, transparent 72%) !important;
  background-size: 12.74% 8.7px, 19.33% 17.7px, 15.6% 13.3px, 14.8% 11.6px, 14.08% 10.1px, 12.4% 9px, 8.58% 6.7px, 5.06% 9.6px, 0.9px 3.8px, 4.3px 4.3px, 0.8px 2.8px, 5.8px 5.8px, 1.8px 4.9px, 5.9px 5.9px, 1px 7px, 5.6px 5.6px, 0.8px 2.5px, 6.1px 6.1px, 1px 4.1px, 4.4px 4.4px, 1.1px 3.5px, 4.9px 4.9px, 2.6px 4.1px, 4.9px 4.9px, 1.6px 3.3px, 4.3px 4.3px, 1.2px 5.3px, 5px 5px, 1.1px 2.4px, 6.1px 6.1px, 1.5px 5.9px, 5px 5px, 0.6px 4.1px, 4.4px 4.4px !important;
  background-position: -0.18% 28.3px, 15.2% 21.5px, 37.04% 37.2px, 54.62% 29.7px, 71.01% 37px, 85.35% 29.9px, 94.99% 36.7px, 100.17% 29.4px, 2.88% 34.2px, 2.49% 37.6px, 10.49% 30.4px, 10% 25.1px, 20.26% 22.5px, 19.78% 26.9px, 22.6% 16.2px, 22.36% 11px, 29.15% 32.4px, 28.77% 34.4px, 37.91% 45px, 37.85% 41px, 39.66% 46px, 39.78% 41.6px, 48.11% 32.5px, 47.71% 28.3px, 58.1% 29.5px, 58.38% 25.8px, 65.47% 44.9px, 65.74% 49.7px, 76.37% 32.6px, 76.3% 27.1px, 85.38% 28.3px, 85.79% 23.7px, 95% 34.4px, 95.19% 30.4px !important;
  filter: brightness(1) !important;
  transition: filter 0.9s ease !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:before {
  top: 0 !important;
  height: 108px !important;
  z-index: 1 !important;
  background-image: radial-gradient(circle 4.5px at left 28.98% bottom 46.6px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 4.5px at left 76.04% bottom 53.8px, #FFF8EA 0, #F9D39A 2.8px, #F2B96B 3.5px, transparent 4.3px),
    radial-gradient(circle 3.8px at left 39.86% bottom 40px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.8px, transparent 3.6px),
    radial-gradient(circle 4.2px at 22.61% 37.8px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.2px, transparent 4px),
    radial-gradient(circle 3.6px at left 94.87% bottom 51.4px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at left 65.61% bottom 31.8px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.5px at 58.32% 52px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px),
    radial-gradient(circle 3.6px at left 37.94% bottom 40.8px, #FFF8EA 0, #F9D39A 2.1px, #F2B96B 2.6px, transparent 3.4px),
    radial-gradient(circle 3.9px at left 47.72% bottom 53.3px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 4.3px at 10.37% 52px, #FFF8EA 0, #F9D39A 2.6px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 4.3px at 20.07% 53.8px, #FFF8EA 0, #F9D39A 2.7px, #F2B96B 3.3px, transparent 4.1px),
    radial-gradient(circle 3.9px at 85.5% 50.2px, #FFF8EA 0, #F9D39A 2.3px, #F2B96B 2.9px, transparent 3.7px),
    radial-gradient(circle 3.5px at left 2.81% bottom 44.3px, #FFF8EA 0, #F9D39A 2px, #F2B96B 2.5px, transparent 3.3px) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100% !important;
  filter: drop-shadow(0 0 2px rgba(242, 185, 107, 0.9)) drop-shadow(0 0 7px rgba(242, 185, 107, 0.55)) drop-shadow(0 0 16px rgba(242, 185, 107, 0.3)) !important;
  transition: background-size 1s linear -0.5s !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:hover:after {
  filter: brightness(1.35) !important;
  transition: filter 1.4s ease 0.3s !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:hover:before {
  background-size: 100% 799.9px, 100% 589.2px, 100% 286.1px, 100% 211.4px, 100% 199.7px, 100% 108.2px, 100% 150px, 100% 96.9px, 100% 108.3px, 100% 89px, 100% 79.1px, 100% 70px, 100% 53px !important;
  transition: background-size 1.8s ease-in -0.31s !important;
}

body {
  background-color: #1C2027 !important;
  background-image: url(https://i.imgur.com/BJFwEvd.png),
    radial-gradient(60em 36em at 50% -10em, rgba(242, 185, 107, 0.09), rgba(242, 185, 107, 0) 64%),
    radial-gradient(44em 30em at 50% 0, rgba(120, 136, 168, 0.14), rgba(120, 136, 168, 0) 70%),
    linear-gradient(180deg, rgba(16, 18, 24, 0) 0%, rgba(16, 18, 24, 0.9) 100%) !important;
  background-size: 128px 128px, auto, auto, auto !important;
  background-repeat: repeat, no-repeat, no-repeat, no-repeat !important;
}

#header .menu,
#header ul.menu,
#header .primary .menu,
#header .dropdown .menu,
#header #user_nav .menu,
#header #greeting .menu,
#small_login,
#header .search [role="tooltip"],
#header .search .tip,
#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul,
#outer #main .expandable.secondary,
#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main .navigation.actions .secondary,
.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown,
#outer #main form.filters.filtering,
#outer #main .filtering form.filters,
#outer #main .filtering .filters,
#outer #main.stats-index dl.statistics,
#outer #main.subscriptions-index dl.subscription.index,
#outer #main.works-navigate ol.chapter.index,
#outer #main.home .browse ul,
#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background-color: #242934 !important;
  background-image: url(https://i.imgur.com/BJFwEvd.png) !important;
  background-size: 128px 128px !important;
  background-repeat: repeat !important;
}

#header .search input[type="submit"]:hover,
#header #search .button:hover,
#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus,
#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus,
#small_login input[type="submit"]:hover,
#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:hover,
#outer #main .actions button:hover,
#outer #main .actions label:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover,
#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main .current,
#outer #main a.current,
#outer #main .html.form a.current,
#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover,
.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
div.autocomplete.dropdown ul li:hover,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected,
#outer #main div.autocomplete.dropdown ul li:hover,
#outer #main div.autocomplete.dropdown ul li.selected,
#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background-image: url(https://i.imgur.com/BJFwEvd.png) !important;
  background-size: 128px 128px !important;
  background-repeat: repeat !important;
}


#outer #main .primary.header ul.actions,
#outer #main .user.home .primary.header ul.actions,
#outer #main .home .header ul.actions {
  position: relative !important;
  z-index: 2 !important;
}

#outer #main.dashboard > h2.heading + ul.navigation.actions,
#outer #main.dashboard > h2.heading + ul.actions,
#outer #main.dashboard .navigation.actions.module {
  position: relative !important;
  z-index: 2 !important;
}