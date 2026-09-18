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
  background-color: #050B11 !important;
  background-image: linear-gradient(180deg, rgba(0, 255, 225, 0.085) 0%, rgba(0, 255, 225, 0.085) 34%, rgba(0, 0, 0, 0.62) 34%, rgba(0, 0, 0, 0.62) 100%),
    radial-gradient(130% 108% at 50% 50%, rgba(0, 0, 0, 0) 52%, rgba(0, 0, 0, 0.72) 100%),
    radial-gradient(70em 44em at 50% 24%, rgba(0, 255, 225, 0.07), rgba(0, 255, 225, 0) 66%),
    radial-gradient(50em 34em at 86% 82%, rgba(255, 0, 89, 0.08), rgba(255, 0, 89, 0) 70%) !important;
  background-size: 100% 3px, 100% 100%, auto, auto !important;
  background-repeat: repeat, no-repeat, no-repeat, no-repeat !important;
  background-attachment: fixed, fixed, fixed, fixed !important;
  background-position: 0 0, 0 0, 0 0, 0 0 !important;
  transition: background-position 100s linear !important;
  color: #E4FAF6 !important;
}

body:hover {
  background-position: 0 300px, 0 0, 0 0, 0 0 !important;
}

#outer {
  position: relative !important;
}

#outer:before {
  content: "" !important;
  position: absolute !important;
  top: 250px !important;
  right: 0 !important;
  width: 190px !important;
  height: 340px !important;
  z-index: 0 !important;
  opacity: 0.11 !important;
  background-image: linear-gradient(270deg, rgba(0, 3, 6, 0) 0%, #000306 100%),
    linear-gradient(90deg, rgba(0, 255, 225, 0.9) 3px, rgba(0, 0, 0, 0) 3px),
    linear-gradient(180deg, rgba(255, 0, 89, 0.9) 2px, rgba(0, 0, 0, 0) 2px) !important;
  background-size: 100% 100%, 11px 100%, 100% 29px !important;
  background-repeat: no-repeat, repeat, repeat !important;
}

#outer #header,
#outer #footer,
#outer #dashboard {
  position: relative !important;
}

#outer {
  background-color: transparent !important;
  background-image: linear-gradient(180deg, rgba(0, 0, 0, 0) 0%, rgba(0, 255, 225, 0.07) 44%, rgba(255, 0, 89, 0.07) 56%, rgba(0, 0, 0, 0) 100%) !important;
  background-size: 100% 220px !important;
  background-repeat: no-repeat !important;
  background-attachment: fixed !important;
  background-position: 0 -260px !important;
  transition: background-position 11s linear !important;
}

body:hover #outer {
  background-position: 0 1700px !important;
}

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
  background: #00FFE1 !important;
  color: #000306 !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 1px solid #00FFE1 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, "DejaVu Sans Mono", monospace !important;
}

h1,
h2,
h3,
#outer #main h1,
#outer #main h2,
#outer #main h3,
#outer #main fieldset legend {
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.06em !important;
  color: #E4FAF6 !important;
}

h4,
h5,
h6,
.heading {
  color: #E4FAF6;
}

a,
a:link,
a:visited,
#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #E4FAF6;
  text-decoration: none;
  border-bottom: none !important;
}

a:hover,
a:focus,
#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #00FFE1;
  text-decoration: none;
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
  color: #00FFE1 !important;
  text-decoration: underline !important;
  text-decoration-color: rgba(0, 255, 225, 0.45) !important;
  text-underline-offset: 0.15em !important;
}

#outer #main .userstuff a:hover {
  color: #7BFFF0 !important;
  text-decoration-color: #7BFFF0 !important;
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
  padding: 3em 1.5em 0 !important;
  margin: 0 0 1em !important;
  border-bottom: none !important;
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
  order: 9 !important;
  width: 100% !important;
  max-width: 62em !important;
  height: 1px !important;
  margin: 1.6em auto 0 !important;
  visibility: visible !important;
  background-size: 100% 1px !important;
  background-repeat: repeat-x !important;
  background-position: 0 0 !important;
  transition: background-position 60s linear !important;
  background-image: linear-gradient(90deg, rgba(0, 255, 225, 0.5) 0%, rgba(0, 255, 225, 0.5) 31%, rgba(0, 0, 0, 0) 31%, rgba(0, 0, 0, 0) 34%, rgba(255, 0, 89, 0.9) 34%, rgba(255, 0, 89, 0.9) 37.5%, rgba(0, 0, 0, 0) 37.5%, rgba(0, 0, 0, 0) 40%, rgba(0, 255, 225, 0.5) 40%, rgba(0, 255, 225, 0.5) 66%, rgba(0, 0, 0, 0) 66%, rgba(0, 0, 0, 0) 67.5%, rgba(0, 255, 225, 0.5) 67.5%, rgba(0, 255, 225, 0.5) 83%, rgba(0, 0, 0, 0) 83%, rgba(0, 0, 0, 0) 85%, rgba(255, 0, 89, 0.9) 85%, rgba(255, 0, 89, 0.9) 86.5%, rgba(0, 0, 0, 0) 86.5%, rgba(0, 0, 0, 0) 88%, rgba(0, 255, 225, 0.5) 88%, rgba(0, 255, 225, 0.5) 100%) !important;
}

body:hover #header:after {
  background-position: -1400px 0 !important;
}

#header a,
#header a:link,
#header a:visited {
  color: #E4FAF6 !important;
  border: none !important;
}

#header .logo,
#header img.logo,
#header .heading sup {
  display: none !important;
}

#header .landmark,
#header label.landmark,
#header .landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  opacity: 0 !important;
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
  background-color: transparent !important;
  color: #E4FAF6 !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 1.2em !important;
  font-weight: 700 !important;
  letter-spacing: 0.3em !important;
  text-indent: 0.3em !important;
  text-transform: uppercase !important;
  padding: 0 !important;
  text-shadow: -2px 0 rgba(255, 0, 89, 0.85), 2px 0 rgba(0, 255, 225, 0.85) !important;
  transition: letter-spacing 0.05s step-end, text-shadow 0.13s step-end !important;
  background-image: linear-gradient(180deg, #E4FAF6 0%, #E4FAF6 60%, rgba(228, 250, 246, 0.35) 60%, rgba(228, 250, 246, 0.35) 100%) !important;
  background-size: 100% 3px !important;
  background-repeat: repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#header .heading a:hover {
  letter-spacing: 0.34em !important;
  text-shadow: -5px 0 rgba(255, 0, 89, 0.95), 5px 0 rgba(0, 255, 225, 0.95) !important;
}

#header .heading a:hover {
  color: #00FFE1 !important;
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
  column-gap: 0.15em !important;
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
  padding: 0.5em 1em !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: rgba(228, 250, 246, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.68em !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  border-radius: 0 !important;
  white-space: nowrap !important;
  transition: color 0.04s step-end, background 0.04s step-end, text-shadow 0.11s step-end !important;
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
  background: rgba(0, 255, 225, 0.1) !important;
  color: #00FFE1 !important;
  text-shadow: -1px 0 rgba(255, 0, 89, 0.8), 1px 0 rgba(0, 255, 225, 0.6) !important;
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
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  background: #080B10 !important;
  color: #E4FAF6 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.75em !important;
  letter-spacing: 0.06em !important;
  padding: 0.55em 0.9em !important;
  margin: 0 !important;
  outline: none !important;
  vertical-align: middle !important;
}

#header .search input:focus,
#header #site_search:focus {
  border-style: solid !important;
  border-color: #00FFE1 !important;
  box-shadow: 3px 3px 0 rgba(255, 0, 89, 0.5) !important;
  color: #E4FAF6 !important;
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
  border: 1px solid rgba(0, 255, 225, 0.4) !important;
  border-radius: 0 !important;
  color: #00FFE1 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.7em !important;
  padding: 0.5em 1em !important;
  cursor: pointer !important;
}

#header .search input[type="submit"]:hover,
#header #search .button:hover {
  background: #00FFE1 !important;
  color: #000306 !important;
  border-color: #00FFE1 !important;
}

#header .search [role="tooltip"],
#header .search .tip {
  background: #0C1017 !important;
  color: rgba(228, 250, 246, 0.74) !important;
  border: 1px solid rgba(0, 255, 225, 0.26) !important;
  border-radius: 0 !important;
  padding: 0.6em 0.9em !important;
  font-size: 0.72em !important;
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
  column-gap: 0.4em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.5em auto 0 !important;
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
  font-size: 0.68em !important;
  padding: 0.45em 0.8em !important;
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
  border-radius: 0 !important;
  background: none !important;
}

#greeting img.icon,
#header #greeting .icon img {
  display: block !important;
  width: 22px !important;
  height: 22px !important;
  border-radius: 0 !important;
  border: 1px solid rgba(0, 255, 225, 0.26) !important;
  background: #0C1017 !important;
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
  padding: 0 !important;
  background: #080B10 !important;
  background-image: none !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 4px 4px 0 rgba(255, 0, 89, 0.55) !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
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
  padding: 0.65em 1.2em !important;
  margin: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.74) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  white-space: normal !important;
  line-height: 1.4 !important;
}

#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus,
#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus {
  background: #00FFE1 !important;
  color: #000306 !important;
  text-decoration: none !important;
}

#small_login {
  width: 20em !important;
  padding: 1em 1.2em !important;
  color: #E4FAF6 !important;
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
  padding: 0.6em 0 0.25em !important;
  color: rgba(228, 250, 246, 0.5) !important;
  font-size: 0.72em !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
}

#small_login input[type="text"],
#small_login input[type="password"] {
  box-sizing: border-box !important;
  width: 100% !important;
  background: #000306 !important;
  border: 1px solid rgba(0, 255, 225, 0.26) !important;
  border-radius: 0 !important;
  color: #E4FAF6 !important;
  padding: 0.5em 0.8em !important;
}

#small_login input[type="submit"],
#small_login .action {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(0, 255, 225, 0.4) !important;
  border-radius: 0 !important;
  color: #00FFE1 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.7em !important;
  padding: 0.5em 1.1em !important;
  margin: 0.6em 0 0 !important;
  cursor: pointer !important;
}

#small_login input[type="submit"]:hover {
  background: #00FFE1 !important;
  color: #000306 !important;
}

#small_login .footnote li {
  display: inline-block !important;
  float: none !important;
  padding: 0 0.6em 0 0 !important;
}

#small_login .footnote a {
  color: rgba(228, 250, 246, 0.5) !important;
  font-size: 0.72em !important;
  padding: 0 !important;
}

#outer #header h2.collections,
#header h2.collections {
  display: block !important;
  background: rgba(0, 255, 225, 0.1) !important;
  background-image: none !important;
  color: #00FFE1 !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 1.15em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  border: 1px solid rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  margin: 1.2em auto 0 !important;
  padding: 0.7em 1.4em !important;
  max-width: 40em !important;
}

#header .donate,
#header .banner,
#outer #admin-banner,
#outer .admin-banner,
#outer .banner {
  background: rgba(0, 255, 225, 0.07) !important;
  background-image: none !important;
  border: 1px solid rgba(0, 255, 225, 0.24) !important;
  border-radius: 0 !important;
  color: #E4FAF6 !important;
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
  border-top: 1px solid rgba(0, 255, 225, 0.13) !important;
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
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: rgba(228, 250, 246, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.66em !important;
  font-weight: 400 !important;
  line-height: 1.5 !important;
  white-space: normal !important;
  text-align: right !important;
}

#dashboard a:hover,
#dashboard a:focus,
#outer #dashboard ul li a:hover {
  color: #00FFE1 !important;
  background: rgba(0, 255, 225, 0.1) !important;
  text-decoration: none !important;
}

#dashboard .current,
#dashboard span.current,
#outer #dashboard ul li span.current {
  background: rgba(0, 255, 225, 0.14) !important;
  color: #00FFE1 !important;
}

#dashboard .current a,
#dashboard span.current a {
  background: transparent !important;
  color: #00FFE1 !important;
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
  padding: 0 !important;
  background: #080B10 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 4px 4px 0 rgba(255, 0, 89, 0.55) !important;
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
  max-width: 64em;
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

#outer #main h2,
#outer #main h2.heading,
#outer #main > h2.heading,
#outer #main .wrapper > h2.heading {
  display: block !important;
}

#outer #main > h2.heading,
#outer #main > .wrapper > h2.heading,
#outer #main h2.heading {
  display: block !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 1.35em !important;
  font-weight: 700 !important;
  line-height: 1.3 !important;
  text-align: center !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  color: #E4FAF6 !important;
  margin: 1.2em 0 1.4em !important;
  clear: both !important;
  overflow-wrap: anywhere !important;
  text-shadow: -2px 0 rgba(255, 0, 89, 0.7), 2px 0 rgba(0, 255, 225, 0.7) !important;
  background-image: linear-gradient(180deg, #E4FAF6 0%, #E4FAF6 60%, rgba(228, 250, 246, 0.35) 60%, rgba(228, 250, 246, 0.35) 100%) !important;
  background-size: 100% 3px !important;
  background-repeat: repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#outer #main > h2.heading:before,
#outer #main > .wrapper > h2.heading:before,
#outer #main > h2.heading:after,
#outer #main > .wrapper > h2.heading:after {
  content: none !important;
  display: none !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  color: #E4FAF6 !important;
  border: none !important;
  background: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main h2.heading a:hover {
  color: #00FFE1 !important;
}

#outer #main > h3.heading,
#outer #main .wrapper > h3.heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > .heading {
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 1.05em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  color: #E4FAF6 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px dashed rgba(0, 255, 225, 0.22) !important;
  padding: 0 0 0.4em !important;
  margin: 2em 0 1em !important;
  text-shadow: -1.5px 0 rgba(255, 0, 89, 0.6), 1.5px 0 rgba(0, 255, 225, 0.6) !important;
}

#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main .blurb .datetime,
#outer #main .datetime,
#outer #main li.comment .posted,
#outer #main .count,
#outer #main span.count,
#outer #main p.character_counter,
#outer #main .filters .count {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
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
  column-gap: 0.3em !important;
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
  margin: 0 0 0.3em !important;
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
  font-size: 0.62em !important;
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
  border: 1px solid #00FFE1 !important;
  border-radius: 0 !important;
  text-shadow: none !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.68em !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  padding: 0.6em 1.15em !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  cursor: pointer !important;
  vertical-align: middle !important;
  box-shadow: 3px 3px 0 rgba(255, 0, 89, 0.5) !important;
  transition: background 0.05s step-end, color 0.05s step-end, box-shadow 0.11s step-end !important;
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
  background: #00FFE1 !important;
  color: #000306 !important;
  border-color: #00FFE1 !important;
  box-shadow: -3px -3px 0 rgba(255, 0, 89, 0.9) !important;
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
#outer #main .actions a.current,
#outer #main .actions a.current:link,
#outer #main .actions a.current:visited,
#outer #main .navigation a.current:link,
#outer #main .navigation a.current:visited,
#outer #main .pagination a.current:link,
#outer #main .html.form a.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  background-color: #00FFE1 !important;
  background-image: none !important;
  color: #000306 !important;
  border: 1px solid #00FFE1 !important;
  border-radius: 0 !important;
  box-shadow: 3px 3px 0 #FF0059 !important;
  text-shadow: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.68em !important;
  font-weight: 700 !important;
  line-height: 1.4 !important;
  padding: 0.6em 1.15em !important;
  white-space: nowrap !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #000306 !important;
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
  border: 1px dashed rgba(0, 255, 225, 0.2) !important;
  color: rgba(228, 250, 246, 0.3) !important;
  box-shadow: none !important;
  opacity: 1 !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  border-color: #00FFE1 !important;
  color: #00FFE1 !important;
}

#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #00FFE1 !important;
  color: #000306 !important;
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
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: rgba(228, 250, 246, 0.4) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.64em !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  padding: 0.6em 1em !important;
  vertical-align: middle !important;
  margin: 0 !important;
}

#outer #main .actions .replied,
#outer #main span.replied,
#outer #main li.comment .replied {
  color: #FF0059 !important;
  border-color: rgba(255, 0, 89, 0.5) !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 0.4em 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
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
  column-gap: 0.3em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 2em auto !important;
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
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .pagination .gap,
#outer #main .pagination li.gap,
#outer #main .pagination span.gap {
  color: rgba(228, 250, 246, 0.3) !important;
  font-size: 0.7em !important;
  padding: 0 0.3em !important;
  letter-spacing: 0.18em !important;
}

#outer #main .pagination .disabled,
#outer #main .pagination span.disabled,
#outer #main .pagination li.previous > span,
#outer #main .pagination li.next > span {
  display: inline-block !important;
  border: 1px dashed rgba(0, 255, 225, 0.18) !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.22) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.68em !important;
  padding: 0.6em 1.15em !important;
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
  margin: 0.3em 0 0 !important;
  padding: 0 !important;
  background: #080B10 !important;
  background-image: none !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 4px 4px 0 rgba(255, 0, 89, 0.55) !important;
  overflow: visible !important;
  text-align: left !important;
  color: #E4FAF6 !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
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
  padding: 0.7em 1.2em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.74) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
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
  background: #00FFE1 !important;
  color: #000306 !important;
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
  font-size: 0.82em !important;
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
  border-top: 1px dashed rgba(0, 255, 225, 0.22) !important;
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
  color: #E4FAF6 !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.1em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.12em !important;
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
  font-size: 0.55em !important;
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
  border-color: rgba(0, 255, 225, 0.13) !important;
  margin-left: 0 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label,
#outer #main .filters dl.range dt label {
  color: rgba(228, 250, 246, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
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
  color: #E4FAF6 !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required {
  color: #00FFE1 !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete,
#outer #main .post .required .warnings {
  color: #E4FAF6 !important;
  font-weight: 400 !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 1.4em !important;
  padding: 0.5em 1em !important;
  background: rgba(0, 255, 225, 0.08) !important;
  border: 1px solid rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  letter-spacing: 0.18em !important;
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
#outer #main p.footnote,
#outer #main .footnote {
  float: none !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  color: rgba(228, 250, 246, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  line-height: 1.7 !important;
  padding: 0 !important;
  margin: 0.4em 0 0.6em !important;
  text-transform: none !important;
}

#outer #main p.character_counter {
  margin: 0.35em 0 0.7em !important;
  font-size: 0.66em !important;
  text-align: right !important;
  text-transform: uppercase !important;
}

#outer #main .footnote a,
#outer #main .footnote a.help {
  color: #00FFE1 !important;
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
  border-top: 1px dashed rgba(0, 255, 225, 0.22) !important;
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
  background: #080B10 !important;
  background-image: none !important;
  color: #E4FAF6 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.55em 0.85em !important;
  transition: border-color 0.12s ease, box-shadow 0.12s ease !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.88em !important;
  line-height: 1.6 !important;
}

#outer #main textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main textarea.mce-editor {
  border-radius: 0 !important;
  padding: 0.9em 1em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.9em !important;
  line-height: 1.9 !important;
  min-height: 9em !important;
  resize: vertical !important;
}

#outer #main select {
  padding-right: 2em !important;
  cursor: pointer !important;
}

#outer #main select[multiple],
#outer #main select[size] {
  border-radius: 0 !important;
  padding: 0.5em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #080B10 !important;
  color: #E4FAF6 !important;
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
  background: #04070B !important;
  background-image: none !important;
  color: #E4FAF6 !important;
  border-style: solid !important;
  border-color: #00FFE1 !important;
  box-shadow: 3px 3px 0 rgba(255, 0, 89, 0.55) !important;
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
  width: 15px !important;
  height: 15px !important;
  min-width: 15px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 1px dashed rgba(0, 255, 225, 0.55) !important;
  border-radius: 0 !important;
  background: #000306 !important;
  box-shadow: none !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  color: #E4FAF6 !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #00FFE1 !important;
  border-style: solid !important;
  border-color: #00FFE1 !important;
  box-shadow: 2px 2px 0 rgba(255, 0, 89, 0.7) !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 1px !important;
  left: 4px !important;
  width: 4px !important;
  height: 8px !important;
  border: solid #000306 !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
  display: block !important;
}

#outer #main input[type="radio"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 3px !important;
  left: 3px !important;
  width: 5px !important;
  height: 5px !important;
  border-radius: 50% !important;
  background: #000306 !important;
  display: block !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  box-shadow: 0 0 0 2px rgba(0, 255, 225, 0.25) !important;
}

#outer #main input[type="radio"] + label,
#outer #main input[type="checkbox"] + label {
  padding-left: 0 !important;
}

#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #080B10 !important;
  color: #E4FAF6 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.45em 0.5em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid rgba(0, 255, 225, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.85em !important;
  padding: 0.45em 1.1em !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: #00FFE1 !important;
  color: #000306 !important;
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
  padding: 0.3em 0.8em !important;
  background: rgba(0, 255, 225, 0.08) !important;
  border: 1px dashed rgba(0, 255, 225, 0.4) !important;
  border-radius: 0 !important;
  color: #E4FAF6 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  letter-spacing: 0.04em !important;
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
  color: #00FFE1 !important;
  font-weight: 400 !important;
  text-decoration: none !important;
}

#outer #main .autocomplete li.added .delete a:hover {
  color: #FF0059 !important;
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
  background: #080B10 !important;
  background-image: none !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 4px 4px 0 rgba(255, 0, 89, 0.55) !important;
  overflow: hidden !important;
  color: #E4FAF6 !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #E4FAF6 !important;
  margin: 0 !important;
  padding: 0 !important;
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
  color: #E4FAF6 !important;
  margin: 0 !important;
  padding: 0.55em 1em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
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
  background: #00FFE1 !important;
  background-image: none !important;
  color: #000306 !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
div.autocomplete.dropdown .notice,
div.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.55em 1em !important;
  color: rgba(228, 250, 246, 0.5) !important;
  font-size: 0.8em !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #FF0059 !important;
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
  padding: 0.6em 1em !important;
  background: rgba(255, 0, 89, 0.1) !important;
  border: 1px solid #FF0059 !important;
  border-radius: 0 !important;
  box-shadow: 3px 3px 0 rgba(0, 255, 225, 0.5) !important;
  text-shadow: none !important;
  color: #FF4B87 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  line-height: 1.7 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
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
  color: #FF4B87 !important;
  background: transparent !important;
}

#outer #main .html.form p.actions,
#outer #main .rtf.form p.actions,
#outer #main #content-html-form p.actions,
#outer #main #content-rtf-form p.actions {
  display: flex !important;
  column-gap: 0.3em !important;
  justify-content: flex-end !important;
  margin: 0 0 0.5em !important;
}

#outer #main .tox-tinymce {
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  background: #080B10 !important;
  background-image: none !important;
  border-color: rgba(0, 255, 225, 0.09) !important;
  box-shadow: none !important;
}

#outer #main .tox .tox-toolbar__group {
  border-color: rgba(0, 255, 225, 0.09) !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #E4FAF6 !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #E4FAF6 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: rgba(0, 255, 225, 0.16) !important;
  color: #E4FAF6 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #00FFE1 !important;
  color: #000306 !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #000306 !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: rgba(228, 250, 246, 0.3) !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: rgba(228, 250, 246, 0.5) !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: rgba(228, 250, 246, 0.5) !important;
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
  margin: 1.2em 0 0 !important;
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
  border-left: 1px dashed rgba(0, 255, 225, 0.3) !important;
  padding: 0 0 3em 38px !important;
  margin: 0 0 0 9px !important;
  overflow: visible !important;
  transition: border-color 0.15s ease !important;
}

#outer #main li.blurb:last-child {
  padding-bottom: 1.2em !important;
}

#outer #main li.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: -6px !important;
  top: 30px !important;
  width: 12px !important;
  height: 12px !important;
  background: rgba(0, 255, 225, 0.55) !important;
  box-shadow: 2px 0 0 rgba(255, 0, 89, 0.7) !important;
  z-index: 2 !important;
  transition: background 0.03s step-end, transform 0.09s step-end, box-shadow 0.16s step-end !important;
}

#outer #main li.blurb:hover {
  border-left-color: #00FFE1 !important;
}

#outer #main li.blurb:hover:before {
  background: #00FFE1 !important;
  box-shadow: 4px 1px 0 rgba(255, 0, 89, 0.95), -3px -1px 0 rgba(0, 255, 225, 0.6), 0 0 14px rgba(0, 255, 225, 0.6) !important;
  transform: translate(-3px, 2px) skewX(-18deg) !important;
}

#outer #main li.blurb:after {
  content: "chk 9f2a-71dd-4c08 · int 0x1f5a · block 41/41 ok" !important;
  display: block !important;
  margin-top: 1.3em !important;
  padding-top: 0.85em !important;
  border-top: 1px dashed rgba(0, 255, 225, 0.16) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  letter-spacing: 0.18em !important;
  text-transform: lowercase !important;
  color: rgba(228, 250, 246, 0.24) !important;
  transition: color 0.22s step-end, letter-spacing 0.22s step-end !important;
}

#outer #main li.blurb:nth-child(4n+2):after {
  content: "chk 3b81-ffa0-9e22 · int 0x04c1 · block 3/3 ok" !important;
}

#outer #main li.blurb:nth-child(4n+3):after {
  content: "chk 00d4-8a17-2f60 · int 0x0b93 · block 1/1 ok" !important;
}

#outer #main li.blurb:nth-child(4n):after {
  content: "chk e7c2-15b9-aa03 · int 0x2f77 · block 12/12 — 1 sector remapped" !important;
}

#outer #main li.blurb:hover:after {
  color: #FF0059 !important;
  letter-spacing: 0.22em !important;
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
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  transform: none !important;
  text-align: left !important;
  color: rgba(228, 250, 246, 0.3) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 10px !important;
  line-height: 1.4 !important;
  white-space: normal !important;
  transition: color 0.12s step-end, transform 0.06s step-end !important;
}

#outer #main li.blurb:hover .header .datetime {
  color: #FF0059 !important;
  transform: translateX(-2px) !important;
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
  display: flex !important;
  flex-wrap: wrap !important;
  order: -1 !important;
  column-gap: 18px !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 0 13px 0 !important;
  padding: 0 !important;
  list-style: none !important;
  text-align: left !important;
  line-height: 1.7 !important;
}

#outer #main .blurb ul.required-tags li {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 1.7 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
  color: rgba(228, 250, 246, 0.48) !important;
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

#outer #main .blurb .required-tags .warning-yes:after {
  content: "WARNINGS" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "CHOSE NOT TO WARN" !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  content: "FINISHED" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "UNFINISHED" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .warning-yes:after {
  color: #FF0059 !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  color: #00FFE1 !important;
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
  margin: 0 0 0.3em 0 !important;
  padding: 0 !important;
  max-width: 34ch !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-weight: 700 !important;
  font-size: 20px !important;
  line-height: 1.4 !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
  color: #E4FAF6 !important;
  border: none !important;
  overflow-wrap: anywhere !important;
  text-shadow: -1px 0 rgba(255, 0, 89, 0.55), 1px 0 rgba(0, 255, 225, 0.55) !important;
  transition: transform 0.09s step-end, letter-spacing 0.14s step-end, text-shadow 0.2s step-end !important;
  background-image: linear-gradient(180deg, #E4FAF6 0%, #E4FAF6 60%, rgba(228, 250, 246, 0.35) 60%, rgba(228, 250, 246, 0.35) 100%) !important;
  background-size: 100% 3px !important;
  background-repeat: repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type {
  color: #FFFFFF !important;
  background-image: linear-gradient(180deg, #FFFFFF 0%, #FFFFFF 60%, rgba(255, 255, 255, 0.5) 60%, rgba(255, 255, 255, 0.5) 100%) !important;
  letter-spacing: 0.08em !important;
  transform: translateX(4px) skewX(-6deg) !important;
  text-shadow: -4px 0 rgba(255, 0, 89, 0.95), 4px 0 rgba(0, 255, 225, 0.95), 0 0 20px rgba(0, 255, 225, 0.4) !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a[rel="author"]:link,
#outer #main .blurb h4.heading a[rel="author"]:visited,
#outer #main .blurb h4.heading a[href*="/users/"],
#outer #main .blurb h4.heading a[href*="/collections/"] {
  display: inline-block !important;
  margin: 0.1em 0 0 !important;
  max-width: none !important;
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
  font-style: italic !important;
  font-size: 13.5px !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  color: rgba(228, 250, 246, 0.5) !important;
  border: none !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  color: #00FFE1 !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
  font-size: 13.5px !important;
  font-style: italic !important;
  color: rgba(228, 250, 246, 0.3) !important;
}

#outer #main .blurb h4.heading img {
  display: inline-block !important;
  width: 13px !important;
  height: 13px !important;
  margin: 0 0 0 0.4em !important;
  vertical-align: baseline !important;
  opacity: 0.6 !important;
}

#outer #main .blurb h4.heading .status,
#outer #main .blurb h4.heading span.status {
  display: inline-block !important;
  margin: 0 0.4em 0.3em 0 !important;
  padding: 0.25em 0.8em !important;
  background: transparent !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb h5.fandoms {
  text-align: left !important;
  margin: 0.45em 0 0 !important;
  padding: 0 !important;
  font-weight: 400 !important;
  font-size: 1em !important;
  border: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  font-weight: 400 !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: #00FFE1 !important;
  border: none !important;
  background: none !important;
  padding: 0 !important;
  transition: text-shadow 0.12s ease !important;
}

#outer #main .blurb h5.fandoms {
  transition: transform 0.12s step-end !important;
}

#outer #main li.blurb:hover h5.fandoms {
  transform: translateX(-3px) !important;
}

#outer #main .blurb h5.fandoms a:hover,
#outer #main li.blurb:hover h5.fandoms a {
  color: #00FFE1 !important;
  text-shadow: -2px 0 rgba(255, 0, 89, 0.85), 2px 0 rgba(0, 255, 225, 0.5) !important;
  text-decoration: none !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
  color: rgba(228, 250, 246, 0.48) !important;
  text-decoration: none !important;
  transition: color 0.12s ease, text-shadow 0.12s ease !important;
}

#outer a.tag:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a:hover {
  background: none !important;
  color: #00FFE1 !important;
  text-shadow: -1px 0 rgba(255, 0, 89, 0.8) !important;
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
  font-weight: 400 !important;
}

#outer #main .tags.commas li:after,
#outer #main ul.commas li:after {
  content: "" !important;
  margin: 0 !important;
}

#outer #main li.blurb ul.tags.commas li:not(:last-child):after,
#outer #main li.blurb ul.tags li:not(:last-child):after {
  content: " · " !important;
  color: rgba(228, 250, 246, 0.2) !important;
  margin: 0 0.15em !important;
}

#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: ", " !important;
  color: rgba(228, 250, 246, 0.3) !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li.relationships a.tag,
#outer #main dl.meta dd.relationship a.tag {
  color: #00FFE1 !important;
}

#outer #main .blurb .tags li.warnings a.tag,
#outer #main dl.meta dd.warning a.tag,
#outer #main dl.meta dd.rating a.tag[href*="Explicit"] {
  color: #FF0059 !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(228, 250, 246, 0.35) !important;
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
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.95 !important;
  color: rgba(228, 250, 246, 0.74) !important;
  max-width: none !important;
  text-align: left !important;
  transition: color 0.18s step-end, transform 0.15s step-end !important;
}

#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 0 !important;
}

#outer #main li.blurb blockquote.userstuff p + p {
  margin-top: 0.6em !important;
}

#outer #main li.blurb:hover blockquote.userstuff {
  transform: translateX(2px) !important;
}

#outer #main li.blurb:hover blockquote.userstuff,
#outer #main li.blurb:hover blockquote.userstuff p {
  color: #E4FAF6 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.4) !important;
}

#outer #main li.blurb ul.series li strong {
  font-weight: 400 !important;
  color: rgba(228, 250, 246, 0.6) !important;
}

#outer #main li.blurb ul.series li a {
  color: #00FFE1 !important;
  font-size: 11px !important;
  text-transform: none !important;
  letter-spacing: 0.04em !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: lowercase !important;
  letter-spacing: 0.08em !important;
  font-size: 10px !important;
  line-height: 2 !important;
  color: rgba(228, 250, 246, 0.28) !important;
  margin: 0 0.3em 0 0 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: lowercase !important;
  letter-spacing: 0.02em !important;
  font-size: 11.5px !important;
  line-height: 2 !important;
  margin: 0 1.1em 0 0 !important;
  color: rgba(228, 250, 246, 0.48) !important;
}

#outer #main .blurb dl.stats dd.kudos {
  color: #FF0059 !important;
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
  color: inherit !important;
}

#outer #main .blurb dl.stats dd a:hover,
#outer #main dl.meta dl.stats dd a:hover {
  color: #00FFE1 !important;
  text-decoration: underline !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb ul.actions {
  margin: 1.1em 0 0 !important;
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
  margin: 0 0 0.5em !important;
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
  margin: 0 12px 0 0 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 9px !important;
  color: rgba(228, 250, 246, 0.35) !important;
}

#outer #main p.status .count:after,
#outer #main p.status span.count:after {
  content: " BOOKMARKS" !important;
  letter-spacing: 0.2em !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #FF0059 !important;
  font-weight: 400 !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user,
#outer #main li.blurb > .user.module {
  background: rgba(0, 255, 225, 0.035) !important;
  border: 1px dashed rgba(0, 255, 225, 0.22) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.3em 0 0 0 !important;
  padding: 1em 1.3em !important;
  overflow-wrap: anywhere !important;
}

#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline {
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.82em !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.5) !important;
}

#outer #main .bookmark .user h5.byline a {
  color: #00FFE1 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.3) !important;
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
  font-size: 11px !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: " " !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  max-width: none !important;
  text-align: left !important;
  margin: 0.5em 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: rgba(228, 250, 246, 0.78) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-size: 14px !important;
  line-height: 1.8 !important;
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
  border-radius: 0 !important;
  border: 1px solid rgba(0, 255, 225, 0.13) !important;
  background: #0C1017 !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.user.blurb .header h4.heading a:first-of-type,
#outer #main li.collection.blurb .header h4.heading a:first-of-type {
  font-size: 19px !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.9em !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  color: rgba(228, 250, 246, 0.7) !important;
}

#outer #main li.user.short.blurb .header.module h5.byline a {
  color: #00FFE1 !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb p.datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime,
#outer #main ol.bookmark.index li.user.short.blurb .datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  transform: none !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0.4em 0 0 !important;
  font-size: 9px !important;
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
  background: rgba(0, 255, 225, 0.06) !important;
  box-shadow: none !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(0, 255, 225, 0.09) !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
  color: rgba(228, 250, 246, 0.45) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  line-height: 2.2 !important;
  text-transform: uppercase !important;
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
  border-radius: 0 !important;
  border: 1px solid rgba(0, 255, 225, 0.13) !important;
  background: #0C1017 !important;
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
  border-radius: 0 !important;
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
  color: #E4FAF6 !important;
}

#outer #main .listbox .heading a {
  color: #E4FAF6 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  color: rgba(228, 250, 246, 0.45) !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a {
  color: #E4FAF6 !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a:hover {
  color: #00FFE1 !important;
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
  margin: 0 !important;
}

#outer #main dl.index dt {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.7em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.45) !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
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
  border-top: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-bottom: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.6em 0 !important;
  margin: 0 auto 2.8em !important;
  max-width: 46em !important;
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
  padding: 0.5em 1.6em 0.35em 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
  font-weight: 400 !important;
  line-height: 2.1 !important;
  overflow-wrap: normal !important;
  opacity: 1 !important;
}

#outer #main dl.meta dt a {
  color: #00FFE1 !important;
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
  padding: 0.3em 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
  font-size: 0.9em !important;
  line-height: 2 !important;
  color: rgba(228, 250, 246, 0.78) !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.meta dd a {
  color: #E4FAF6 !important;
}

#outer #main dl.meta dd a:hover {
  color: #00FFE1 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.62em !important;
  color: rgba(228, 250, 246, 0.3) !important;
  opacity: 1 !important;
  margin: 0 0.3em 0 0 !important;
  line-height: 2.1 !important;
  white-space: nowrap !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  font-size: 0.7em !important;
  margin: 0 1.1em 0 0 !important;
  color: rgba(228, 250, 246, 0.6) !important;
  line-height: 2.1 !important;
  white-space: nowrap !important;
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
  column-gap: 0.3em !important;
  width: auto !important;
  margin: 0 0 1.75em 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: block !important;
  margin: 0 0 0.3em !important;
}

#workskin,
#outer #main #workskin {
  box-sizing: border-box !important;
  max-width: 38em !important;
  margin: 0 auto !important;
  padding: 0 0 3em !important;
  font-size: 1em !important;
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
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
}

#outer #main #workskin .userstuff {
  font-size: 1.02em !important;
  line-height: 2.05 !important;
  letter-spacing: 0 !important;
  color: rgba(228, 250, 246, 0.88) !important;
  text-shadow: -0.4px 0 rgba(255, 0, 89, 0.2), 0.4px 0 rgba(0, 255, 225, 0.2) !important;
}

#outer #main #workskin #chapters div.userstuff,
#outer #main #workskin .userstuff[role="article"],
#outer #main #workskin div.userstuff.module {
  background-color: transparent !important;
  background-image: linear-gradient(180deg, rgba(228, 250, 246, 0.92) 0%, rgba(228, 250, 246, 0.92) 60%, rgba(228, 250, 246, 0.58) 60%, rgba(228, 250, 246, 0.58) 100%) !important;
  background-size: 100% 3px !important;
  background-repeat: repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#outer #main #workskin #chapters div.userstuff a,
#outer #main #workskin #chapters div.userstuff code,
#outer #main #workskin #chapters div.userstuff pre,
#outer #main #workskin .userstuff[role="article"] a,
#outer #main #workskin div.userstuff.module a,
#outer #main #workskin .userstuff[role="article"] code,
#outer #main #workskin .userstuff[role="article"] pre,
#outer #main #workskin .userstuff[role="article"] kbd,
#outer #main #workskin .userstuff[role="article"] samp,
#outer #main #workskin div.userstuff.module code,
#outer #main #workskin div.userstuff.module pre {
  -webkit-text-fill-color: #00FFE1 !important;
}

#outer #main #workskin #chapters div.userstuff ::selection,
#outer #main #workskin #chapters div.userstuff::selection,
#outer #main #workskin .userstuff[role="article"] ::selection,
#outer #main #workskin div.userstuff.module ::selection,
#outer #main #workskin .userstuff[role="article"]::selection,
#outer #main #workskin div.userstuff.module::selection {
  background: #00FFE1 !important;
  color: #000306 !important;
  -webkit-text-fill-color: #000306 !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: rgba(228, 250, 246, 0.86);
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  margin: 2em 0 !important;
  padding: 0 0 0 1.6em !important;
  background: transparent !important;
  border: none !important;
  border-left: 1px dashed rgba(0, 255, 225, 0.5) !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.66) !important;
  font-style: italic !important;
}

#outer #main .userstuff hr,
#outer #main #workskin .userstuff hr {
  border: 0 !important;
  border-top: 1px dashed rgba(0, 255, 225, 0.3) !important;
  width: 100% !important;
  height: auto !important;
  margin: 3em 0 !important;
  background: transparent !important;
}

#outer #main .userstuff hr:after,
#outer #main #workskin .userstuff hr:after {
  content: "▚▚ SIGNAL LOSS ▚▚" !important;
  display: block !important;
  margin-top: 12px !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  letter-spacing: 0.28em !important;
  color: #FF0059 !important;
  text-align: center !important;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp,
#workskin .userstuff tt,
#outer #main .userstuff pre,
#outer #main .userstuff code {
  background: #080B10 !important;
  color: #00FFE1 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  color: #E4FAF6 !important;
  border-color: rgba(0, 255, 225, 0.13) !important;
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
  color: #E4FAF6 !important;
  margin: 1.6em 0 0.6em !important;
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
  border-top: 1px dashed rgba(0, 255, 225, 0.22) !important;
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
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-weight: 700 !important;
  text-align: center !important;
  font-size: 1.55em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.06em !important;
  color: #E4FAF6 !important;
  background: none !important;
  border: none !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  overflow-wrap: anywhere !important;
  text-shadow: -3px 0 rgba(255, 0, 89, 0.8), 3px 0 rgba(0, 255, 225, 0.8) !important;
  transition: text-shadow 0.14s step-end, letter-spacing 0.06s step-end !important;
  background-image: linear-gradient(180deg, #E4FAF6 0%, #E4FAF6 60%, rgba(228, 250, 246, 0.35) 60%, rgba(228, 250, 246, 0.35) 100%) !important;
  background-size: 100% 3px !important;
  background-repeat: repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#outer #main #workskin .preface .title a,
#outer #main #workskin .chapter .title a {
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

#outer #main #workskin .preface h2.title:hover,
#outer #main #workskin .preface .title:hover {
  letter-spacing: 0.09em !important;
  text-shadow: -6px 0 rgba(255, 0, 89, 0.95), 6px 0 rgba(0, 255, 225, 0.95), 0 0 24px rgba(0, 255, 225, 0.3) !important;
}

#outer #main #workskin .chapter h3.title,
#outer #main #workskin .chapter .title {
  font-size: 1.1em !important;
  line-height: 1.5 !important;
  letter-spacing: 0.14em !important;
  margin: 0 0 1.4em !important;
  text-shadow: -2px 0 rgba(255, 0, 89, 0.7), 2px 0 rgba(0, 255, 225, 0.7) !important;
}

#outer #main #workskin .preface .title a,
#outer #main #workskin .chapter .title a {
  border: none !important;
  color: #E4FAF6 !important;
  text-decoration: none !important;
}

#outer #main #workskin .preface .title a:hover,
#outer #main #workskin .chapter .title a:hover {
  color: #00FFE1 !important;
}

#outer #main #workskin .preface .title img {
  width: 14px !important;
  height: 14px !important;
  vertical-align: middle !important;
  opacity: 0.6 !important;
}

#outer #main #workskin .preface .byline,
#outer #main #workskin .preface h3.byline {
  display: block !important;
  text-align: center !important;
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
  font-style: italic !important;
  font-size: 0.95em !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: rgba(228, 250, 246, 0.5) !important;
  border: none !important;
  margin: 0.6em 0 2.6em !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .byline a {
  color: rgba(228, 250, 246, 0.7) !important;
  border: none !important;
}

#outer #main #workskin .preface .byline a:hover {
  color: #00FFE1 !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .end.notes.module,
#outer #main #workskin .preface div.series,
#outer #main #workskin .preface div.children,
#outer #main #workskin .preface div.associations {
  background: transparent !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.64em !important;
  font-weight: 400 !important;
  color: #00FFE1 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.7em !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
  font-size: 0.92em !important;
  font-style: italic !important;
  line-height: 1.9 !important;
  color: rgba(228, 250, 246, 0.7) !important;
}

#outer #main #workskin .preface .jump,
#outer #main #workskin div.preface .jump {
  margin: 0.9em 0 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.45) !important;
}

#outer #main #workskin .preface .jump a {
  color: #00FFE1 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  line-height: 1.9 !important;
  color: rgba(228, 250, 246, 0.7) !important;
}

#outer #main #workskin .preface div.series a,
#outer #main #workskin .preface div.children a,
#outer #main #workskin .preface span.series a {
  color: #00FFE1 !important;
}

#workskin #chapters > div.userstuff > p:first-of-type:first-letter,
#workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#workskin div.userstuff.module > p:first-of-type:first-letter {
  float: left;
  margin: 0.08em 0.14em 0 0;
  padding: 0;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif;
  font-size: 3.4em;
  line-height: 0.86;
  font-weight: 700;
  background: none;
  color: #00FFE1;
  -webkit-text-fill-color: #00FFE1;
  border: none;
  text-shadow: -3px 0 rgba(255, 0, 89, 0.9), 3px 0 rgba(0, 255, 225, 0.6);
}

#outer #main #workskin .chapter .module {
  background-color: transparent !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .userstuff[role="article"] {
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
  max-width: 42em !important;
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
  border-top: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-bottom: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2.4em 0 !important;
  padding: 1.4em 0 !important;
  color: rgba(228, 250, 246, 0.6) !important;
  font-family: "Helvetica Neue", "Segoe UI", Avenir, "Avenir Next", system-ui, sans-serif !important;
  font-size: 0.92em !important;
  line-height: 2 !important;
  text-align: left !important;
}

#outer #main p.kudos:before,
#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "◈ ACK 0x1F5A" !important;
  display: block !important;
  margin-bottom: 0.8em !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.24em !important;
  text-shadow: -1px 0 rgba(255, 0, 89, 0.8) !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander,
#outer #main .kudos_collapser {
  color: rgba(228, 250, 246, 0.8) !important;
  background: none !important;
  border: none !important;
  padding: 0 !important;
  font: inherit !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #00FFE1 !important;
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
  background: transparent !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.7em !important;
  font-weight: 400 !important;
  color: rgba(228, 250, 246, 0.5) !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main .post.comment h4.heading a {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 1.1em !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #00FFE1 !important;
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
  font-size: 0.7em !important;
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
  column-gap: 0.35em !important;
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
  border: 1px solid rgba(0, 255, 225, 0.2) !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.5) !important;
  font-size: 0.68em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.6em 1.15em !important;
  cursor: pointer !important;
}

#outer #main .post.comment p.submit a:hover {
  color: #E4FAF6 !important;
  border-color: rgba(0, 255, 225, 0.5) !important;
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
  border-left: 1px dashed rgba(0, 255, 225, 0.2) !important;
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
  border-top: 1px solid rgba(0, 255, 225, 0.1) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.7em 0 1.7em 34px !important;
  margin: 0 !important;
  overflow: visible !important;
}

#outer #main li.comment:before {
  content: "" !important;
  position: absolute !important;
  left: 2px !important;
  top: 2.1em !important;
  width: 10px !important;
  height: 10px !important;
  background: rgba(0, 255, 225, 0.55) !important;
  box-shadow: 2px 0 0 rgba(255, 0, 89, 0.7) !important;
  border: none !important;
  transition: background 0.03s step-end, transform 0.09s step-end, box-shadow 0.16s step-end !important;
}

#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment:hover:before,
#outer #main li.comment.unread:before,
#outer #main .inbox li.unread:before {
  background: #00FFE1 !important;
  box-shadow: 3px 1px 0 rgba(255, 0, 89, 0.95), -2px -1px 0 rgba(0, 255, 225, 0.5) !important;
  transform: skewX(-14deg) !important;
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
  margin: 0 0 0.7rem 0 !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.8em !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  line-height: 1.5 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #00FFE1 !important;
  border: none !important;
}

#outer #main li.comment .byline a:hover,
#outer #main li.comment:hover > h4.byline a,
#outer #main li.comment:hover > .byline a {
  color: #00FFE1 !important;
  text-shadow: -1.5px 0 rgba(255, 0, 89, 0.85), 1.5px 0 rgba(0, 255, 225, 0.5) !important;
}

#outer #main li.comment .byline .parent,
#outer #main li.comment .byline .parent a {
  color: rgba(228, 250, 246, 0.5) !important;
}

#outer #main li.comment .byline .unreviewed,
#outer #main li.comment .byline .status {
  color: rgba(228, 250, 246, 0.45) !important;
  font-style: normal !important;
  font-size: 0.85em !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main li.comment p.edited,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  transform: none !important;
  width: auto !important;
  margin: 0.3rem 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: rgba(228, 250, 246, 0.3) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  font-size: 0.64em !important;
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
  width: 48px !important;
  height: 48px !important;
  margin: 0 1rem 0.5rem 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 rgba(255, 0, 89, 0.5) !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 0 !important;
  filter: saturate(0) contrast(1.25) !important;
  transition: filter 0.2s ease !important;
}

#outer #main li.comment:hover .icon img {
  filter: saturate(1) contrast(1) !important;
}

#outer #main li.comment .icon .anonymous,
#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon span.icon {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border-radius: 0 !important;
  background: rgba(0, 255, 225, 0.06) !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-style: normal !important;
  color: rgba(228, 250, 246, 0.82) !important;
  font-size: 0.92em !important;
  line-height: 1.9 !important;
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
  color: rgba(228, 250, 246, 0.5) !important;
  font-size: 0.78em !important;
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
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  margin: 0 !important;
  border-radius: 0 !important;
}

#outer #main li.comment ul.actions label:hover input[type="checkbox"] {
  border-color: #000306 !important;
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
  border-left: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.4em 0 0.4em 1.4em !important;
  color: #E4FAF6 !important;
}

form.filters {
  margin-top: 1.2em;
}

#outer #main form.filters.filtering,
#outer #main .filtering form.filters,
#outer #main .filtering .filters {
  background: #080B10 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  box-shadow: 4px 4px 0 rgba(255, 0, 89, 0.55), 0 0 60px rgba(0, 0, 0, 0.8) !important;
  padding: 1em 1.2em 1.4em !important;
}

.inbox {
  float: left;
  clear: left;
  box-sizing: border-box;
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
  color: #E4FAF6 !important;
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
  padding: 0.7em 1em !important;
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
  color: rgba(228, 250, 246, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#outer #main .filters dt.sort label,
#outer #main .filters dt.search label,
#outer #main .filters dt.autocomplete label,
#outer #main .filters dt.language label,
#outer #main .filters .range dt label {
  font-size: 1em !important;
  color: rgba(228, 250, 246, 0.5) !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 1.8em 0 0.4em !important;
  padding: 0 0 0.35em !important;
  border-bottom: 1px dashed rgba(0, 255, 225, 0.22) !important;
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
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 1.05em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.12em !important;
  color: #E4FAF6 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters .filter-toggle,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  margin: 0.2em 0 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.7) !important;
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
  color: rgba(228, 250, 246, 0.7) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 1em !important;
  font-weight: 400 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  white-space: normal !important;
  cursor: pointer !important;
}

#outer #main .filters .expander:before,
#outer #main #work-filters .expander:before {
  content: "▸" !important;
  position: absolute !important;
  left: 0 !important;
  top: 0.45em !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 1.05em !important;
  line-height: 1.4 !important;
}

#outer #main .filters .expanded .expander:before,
#outer #main #work-filters .expanded .expander:before {
  content: "▾" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters .expander:focus {
  color: #00FFE1 !important;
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
  width: 13px !important;
  height: 13px !important;
  min-width: 13px !important;
  margin: 0 0.5em 0 0 !important;
  vertical-align: text-bottom !important;
  border-radius: 0 !important;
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
  color: rgba(228, 250, 246, 0.75) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  letter-spacing: 0.02em !important;
  cursor: pointer !important;
}

#outer #main .filters input:checked + .indicator + span,
#outer #main .filters input:checked ~ span,
#outer #main #inbox-filters input:checked ~ span {
  color: #00FFE1 !important;
  font-weight: 400 !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count {
  margin-left: 0.3em !important;
  font-size: 0.85em !important;
  color: rgba(228, 250, 246, 0.3) !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  width: 100% !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  font-size: 0.85em !important;
}

#outer #main .filters .range dd,
#outer #main .filters .more dd.search,
#outer #main .filters .more dt.search {
  margin: 0 0 0.4em !important;
}

#outer #main .filters .warning {
  font-weight: 400 !important;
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
  border-top: 1px solid rgba(0, 255, 225, 0.09) !important;
  margin: 1em 0 !important;
  padding: 0.9em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.3em !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 0 0.3em !important;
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
  border: 1px solid rgba(0, 255, 225, 0.2) !important;
  border-radius: 0 !important;
  color: rgba(228, 250, 246, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.6em 1.15em !important;
  cursor: pointer !important;
}

#outer #main fieldset.actions a:hover {
  color: #E4FAF6 !important;
  border-color: rgba(0, 255, 225, 0.5) !important;
  text-decoration: none !important;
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
  background: #080B10 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
  background: transparent !important;
  color: rgba(228, 250, 246, 0.38) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
  font-weight: 400 !important;
  line-height: 1 !important;
  white-space: nowrap !important;
  opacity: 1 !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
  background: transparent !important;
  text-align: right !important;
  color: #E4FAF6 !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  font-size: 1.6em !important;
  line-height: 1 !important;
  text-shadow: -2px 0 rgba(255, 0, 89, 0.8), 2px 0 rgba(0, 255, 225, 0.8) !important;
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
  color: rgba(228, 250, 246, 0.5) !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index select,
#outer #main.stats-index form select {
  width: auto !important;
  min-width: 8em !important;
  font-size: 0.82em !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
  padding: 1rem 0 !important;
  margin: 0 !important;
  width: 100% !important;
  text-align: left !important;
  color: #E4FAF6 !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5,
#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index ul.statistics > li > h5 {
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  color: #E4FAF6 !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index .index h4 {
  font-size: 1.35em !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.13) !important;
  padding-bottom: 0.3em !important;
  margin: 2rem 0 0.3rem !important;
}

#outer #main.stats-index ul.statistics > li > h5,
#outer #main.stats-index .index h5 {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.4) !important;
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
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.88em !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: rgba(228, 250, 246, 0.6) !important;
  opacity: 1 !important;
}

#outer #main.stats-index .index li > dl > dt a {
  color: #E4FAF6 !important;
  font-size: 1em !important;
}

#outer #main.stats-index .index li > dl > dt a:hover {
  color: #00FFE1 !important;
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
  font-size: 1em !important;
  color: rgba(228, 250, 246, 0.6) !important;
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: none !important;
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index dl.stats dt.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 8.5px !important;
  color: rgba(228, 250, 246, 0.3) !important;
  margin: 0 0.3em 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  font-size: 11px !important;
  color: rgba(228, 250, 246, 0.6) !important;
  margin: 0 1.1em 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index dl.stats dd.kudos {
  color: #00FFE1 !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #080B10 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
  background: transparent !important;
  color: rgba(228, 250, 246, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  text-align: left !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  overflow-wrap: anywhere !important;
  opacity: 1 !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
  background: transparent !important;
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #E4FAF6 !important;
  text-decoration: none !important;
  font-size: 1.1em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(228, 250, 246, 0.45) !important;
  font-style: normal !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.62em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #080B10 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
  margin: 0 !important;
  padding: 0.95em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #E4FAF6 !important;
  text-decoration: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.88em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #00FFE1 !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  display: inline !important;
  position: static !important;
  transform: none !important;
  margin-left: 0.8em !important;
  color: rgba(228, 250, 246, 0.35) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.64em !important;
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
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 1.1em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  color: #E4FAF6 !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.13) !important;
  padding: 0 0 0.35em !important;
  margin: 0 0 0.8em !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a {
  background: transparent !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.85em !important;
  color: #E4FAF6 !important;
}

#outer #main .splash .favorite li a:hover {
  color: #00FFE1 !important;
}

#outer #main.home .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  margin: 0 !important;
  padding: 0 2em !important;
  list-style: none !important;
  background: #080B10 !important;
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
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
  border-bottom: 1px solid rgba(0, 255, 225, 0.09) !important;
}

#outer #main.home .browse li:last-child {
  border-bottom: none !important;
}

#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  padding: 1.05em 0 1.05em 3.4em !important;
  background: none !important;
  color: #E4FAF6 !important;
  text-decoration: none !important;
  font-family: Futura, "Century Gothic", "Trebuchet MS", "Avenir Next", sans-serif !important;
  font-size: 17px !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.08em !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 22px !important;
  color: #00FFE1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10px !important;
  letter-spacing: 0.2em !important;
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
  color: #00FFE1 !important;
  text-decoration: none !important;
}

#outer #main.home .browse p {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  color: rgba(228, 250, 246, 0.62) !important;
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
  border: 1px dashed rgba(0, 255, 225, 0.3) !important;
  border-radius: 0 !important;
  border-collapse: separate !important;
  border-spacing: 0 !important;
  color: #E4FAF6 !important;
  width: 100% !important;
  margin: 1em 0 1.6em !important;
  overflow: hidden !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.5em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.7em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(228, 250, 246, 0.45) !important;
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
  background: rgba(0, 255, 225, 0.04) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.13) !important;
  padding: 0.7em 1em !important;
  color: rgba(228, 250, 246, 0.45) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}

#outer #main td,
td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.07) !important;
  padding: 0.7em 1em !important;
  color: #E4FAF6 !important;
  font-size: 0.85em !important;
  vertical-align: middle !important;
}

#outer #main tbody tr:last-child td {
  border-bottom: none !important;
}

#outer #main tbody tr:hover td {
  background: rgba(0, 255, 225, 0.03) !important;
}

#outer #main tfoot td {
  border-top: 1px solid rgba(0, 255, 225, 0.13) !important;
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
  background: rgba(0, 255, 225, 0.06) !important;
  background-image: none !important;
  color: #E4FAF6 !important;
  border: 1px dashed rgba(0, 255, 225, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: 3px 3px 0 rgba(255, 0, 89, 0.4) !important;
  padding: 0.9em 1.3em !important;
  margin: 0 0 1.2em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  line-height: 1.7 !important;
}

#outer #main .caution,
#outer #main .flash.caution,
.caution,
.flash.caution {
  background: rgba(0, 255, 225, 0.11) !important;
  color: #7BFFF0 !important;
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
  background: rgba(255, 0, 89, 0.1) !important;
  border-color: rgba(255, 0, 89, 0.7) !important;
  box-shadow: 3px 3px 0 rgba(0, 255, 225, 0.4) !important;
  color: #E4FAF6 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #00FFE1 !important;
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
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(0, 255, 225, 0.13) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #E4FAF6 !important;
  margin: 1em 0 !important;
  padding: 1.25em 1.75em !important;
  list-style: none !important;
}

#outer #main ul.notes li,
#outer #main ul.notes li a {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #E4FAF6 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  line-height: 1.8 !important;
}

#outer #main ul.notes li a {
  color: #00FFE1 !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #080B10 !important;
  background-image: none !important;
  color: #E4FAF6 !important;
  border: 1px dashed rgba(0, 255, 225, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: 6px 6px 0 rgba(255, 0, 89, 0.6), 0 30px 60px -30px rgba(0, 0, 0, 0.95) !important;
}

#modal .heading,
#outer #tos_prompt .heading,
#modal h2,
#modal h3 {
  color: #E4FAF6 !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.13) !important;
  padding-bottom: 0.4em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #00FFE1 !important;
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
  border: 1px solid rgba(0, 255, 225, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #00FFE1 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.72em !important;
  padding: 0.55em 1.2em !important;
}

#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background: #00FFE1 !important;
  color: #000306 !important;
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
  color: rgba(0, 255, 225, 0.7) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  vertical-align: middle !important;
}

#outer .symbol.question span,
#outer a.question span,
#outer .symbol span {
  display: inline-block !important;
  box-sizing: border-box !important;
  min-width: 1.5em !important;
  height: 1.5em !important;
  border: 1px solid rgba(0, 255, 225, 0.45) !important;
  border-radius: 0 !important;
  background: transparent !important;
  background-image: none !important;
  color: #00FFE1 !important;
  font-size: 0.7em !important;
  line-height: 1.4em !important;
  text-align: center !important;
  padding: 0 0.3em !important;
}

#outer a.question:hover span,
#outer .symbol.question a:hover span {
  background: #00FFE1 !important;
  color: #000306 !important;
  border-color: #00FFE1 !important;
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
  filter: brightness(0) invert(88%) !important;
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
  color: rgba(228, 250, 246, 0.38) !important;
  border: none !important;
  border-top: 1px dashed rgba(0, 255, 225, 0.22) !important;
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
  color: rgba(0, 255, 225, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.6em !important;
  font-weight: 400 !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(0, 255, 225, 0.13) !important;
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
  color: rgba(228, 250, 246, 0.38) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  line-height: 2 !important;
  letter-spacing: 0.04em !important;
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
  color: rgba(228, 250, 246, 0.38) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 1em !important;
  font-weight: 400 !important;
  line-height: 2 !important;
  text-transform: none !important;
  letter-spacing: 0.04em !important;
  cursor: pointer !important;
}

#footer ul li form.button_to button {
  font-size: 1em !important;
}

#footer a:hover,
#footer .menu li button:hover {
  background: transparent !important;
  color: #00FFE1 !important;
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
  color: #E4FAF6 !important;
}

#outer #main .clear {
  clear: both !important;
}