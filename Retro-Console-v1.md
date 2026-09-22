```css

html,
body,
#outer,
#outer .wrapper,
#inner {
  background-color: #05060f !important;
}

body,
#outer {
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
}

body {
  -webkit-font-smoothing: auto !important;
  font-smooth: auto !important;
}

.toggled form,
.dynamic form,
.secondary,
.dropdown {
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
}

#outer .wrapper,
#inner {
  background-image: none !important;
  background-color: transparent !important;
  box-shadow: none !important;
}

#outer {
  background-color: #05060f !important;
  background-image: linear-gradient(rgba(0, 0, 0, 0.22) 50%, transparent 50%), radial-gradient(ellipse at center, transparent 55%, rgba(0, 0, 0, 0.6) 100%), conic-gradient(from 270deg at 2px 2px, rgba(120, 140, 255, 0.16) 90deg, transparent 90deg), linear-gradient(180deg, rgba(22, 39, 158, 0.25) 0, rgba(22, 39, 158, 0) 420px) !important;
  background-size: 100% 4px, 100% 100%, 12px 12px, 100% 100% !important;
  background-position: 0 0, 0 0, 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat, repeat, no-repeat !important;
  background-attachment: scroll, fixed, scroll, scroll !important;
  box-shadow: none !important;
}

#outer .wrapper {
  box-shadow: none !important;
}

h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-weight: normal !important;
}

a,
a:link,
a:visited {
  color: #ffffff !important;
  text-decoration: none !important;
}

a:hover,
a:focus {
  color: #ffe14d !important;
  text-decoration: none !important;
}

#header {
  position: relative !important;
  margin: 0 0 30px !important;
  padding: 58px 20px 30px !important;
  text-align: center !important;
  border-bottom: 3px solid #f4f4f4 !important;
  box-shadow: 0 2px 0 #1a1a2e !important;
  background-color: #000000 !important;
  background-image: linear-gradient(#ffffff, #ffffff), linear-gradient(#ffffff, #ffffff), linear-gradient(#9fd8ff, #9fd8ff), linear-gradient(#ffffff, #ffffff), linear-gradient(#ffe14d, #ffe14d), linear-gradient(#ffffff, #ffffff), linear-gradient(#9fd8ff, #9fd8ff), linear-gradient(#ffffff, #ffffff), linear-gradient(180deg, #000000 0, #050a38 55%, #16279e 100%) !important;
  background-size: 3px 3px, 2px 2px, 3px 3px, 2px 2px, 3px 3px, 2px 2px, 2px 2px, 2px 2px, auto !important;
  background-repeat: no-repeat !important;
  background-position: 8% 22%, 19% 58%, 31% 14%, 64% 30%, 78% 12%, 88% 52%, 95% 24%, 45% 8%, 0 0 !important;
}

#header .logo,
#header img.logo,
#header h1.heading sup {
  display: none !important;
}

#header h1.heading {
  position: relative !important;
  float: none !important;
  height: auto !important;
  margin: 0 auto !important;
  padding: 0 !important;
  text-align: center !important;
  font-size: 1em !important;
}

#header h1.heading a {
  display: inline-block !important;
  font-family: "Times New Roman", Times, Georgia, serif !important;
  font-size: 56px !important;
  font-weight: bold !important;
  line-height: 1.1 !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #ffffff !important;
  background: linear-gradient(180deg, #ffffff 18%, #9fd8ff 46%, #3a6bff 72%, #1a2a9e 100%) !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: transparent !important;
  -webkit-text-stroke: 1px #0a0f40 !important;
  filter: drop-shadow(3px 3px 0 #000000) drop-shadow(0 0 14px rgba(90, 140, 255, 0.55)) !important;
  text-decoration: none !important;
}

#header h1.heading a:hover {
  filter: drop-shadow(3px 3px 0 #000000) drop-shadow(0 0 18px rgba(255, 225, 77, 0.7)) !important;
}

#header h1.heading:after {
  content: "-  PRESS START  -" !important;
  display: block !important;
  margin-top: 14px !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 15px !important;
  font-weight: normal !important;
  letter-spacing: 0.3em !important;
  white-space: pre !important;
  color: #ffe14d !important;
  text-shadow: 2px 2px 0 #000000 !important;
}

#header #greeting,
#header #login {
  position: absolute !important;
  top: 12px !important;
  right: 12px !important;
  float: none !important;
  margin: 0 !important;
  padding: 5px 10px !important;
  text-align: left !important;
  font-size: 13px !important;
  background: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  opacity: 1 !important;
  z-index: 60 !important;
}

#header .user,
#header .user:hover {
  opacity: 1 !important;
}

#header #greeting .icon {
  float: left !important;
  width: 24px !important;
  height: 24px !important;
  margin: 0 8px 0 0 !important;
  padding: 0 !important;
  border: 0 !important;
  border-radius: 0 !important;
  overflow: hidden !important;
  background: none !important;
}

#header #greeting .icon img {
  display: block !important;
  float: none !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  border: 0 !important;
}

#header #greeting > ul.user,
#header #login p.user {
  float: none !important;
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#header #greeting ul.user > li {
  display: inline-block !important;
  float: none !important;
  margin: 0 6px !important;
}

#header #greeting ul.user > li > a,
#header #login p.user a,
#header #greeting button,
#header #greeting input[type="submit"] {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  text-shadow: 1px 1px 0 #000000 !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  cursor: pointer !important;
}

#header #greeting > ul > li:first-child > a {
  color: #7fe7ff !important;
}

#header #greeting ul.user > li > a:hover,
#header #greeting ul.user > li > a:focus,
#header #greeting button:hover,
#header #login p.user a:hover,
#header #greeting .open > a,
#header #greeting .dropdown:hover > a {
  color: #ffe14d !important;
  background: none !important;
}

#small_login {
  top: 100% !important;
  right: 0 !important;
  left: auto !important;
  margin-top: 8px !important;
  padding: 12px 14px !important;
  text-align: left !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 4px 4px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#small_login dt,
#small_login label {
  color: #7fe7ff !important;
}

#header .primary {
  position: relative !important;
  display: inline-block !important;
  float: none !important;
  width: auto !important;
  margin: 26px auto 0 !important;
  padding: 7px 12px !important;
  text-align: center !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  z-index: 50 !important;
}

#header .primary > li,
#header .primary .search {
  float: none !important;
  display: inline-block !important;
  vertical-align: middle !important;
}

#header .primary > li > a {
  position: relative !important;
  display: block !important;
  padding: 5px 16px 5px 30px !important;
  background: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 16px !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#header .primary > li > a:before {
  content: "▶" !important;
  position: absolute !important;
  left: 10px !important;
  top: 50% !important;
  margin-top: -0.65em !important;
  font-size: 12px !important;
  line-height: 1.3em !important;
  color: #ffffff !important;
  opacity: 0 !important;
}

#header .primary > li > a:hover,
#header .primary > li > a:focus,
#header .primary .dropdown:hover > a,
#header .primary .open > a {
  background: none !important;
  color: #ffe14d !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#header .primary > li > a:hover:before,
#header .primary > li > a:focus:before,
#header .primary .dropdown:hover > a:before,
#header .primary .open > a:before {
  opacity: 1 !important;
}

#header #greeting form,
#header #greeting form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#header .primary .menu,
#header ul.menu,
#header #greeting .menu {
  min-width: 13em !important;
  margin-top: 4px !important;
  padding: 6px 0 !important;
  text-align: left !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#header #greeting .menu {
  right: 0 !important;
  left: auto !important;
}

#header .primary .menu li,
#header ul.menu li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#header .primary .menu a,
#header ul.menu a {
  position: relative !important;
  display: block !important;
  padding: 4px 14px 4px 30px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#header .primary .menu a:before,
#header ul.menu a:before {
  content: "▶" !important;
  position: absolute !important;
  left: 12px !important;
  font-size: 11px !important;
  opacity: 0 !important;
}

#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: transparent !important;
  color: #ffe14d !important;
  text-decoration: none !important;
}

#header .primary .menu a:hover:before,
#header ul.menu a:hover:before,
#header .primary .menu a:focus:before,
#header ul.menu a:focus:before {
  opacity: 1 !important;
}

#header .search,
#header .search:hover,
#header .search:focus,
#header #site_search,
#header .search fieldset {
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#header .search p {
  display: inline-block !important;
  margin: 0 0 0 10px !important;
}

#header .search .tip {
  display: none !important;
}

#header .search input.text,
#header #site_search {
  width: 190px !important;
  height: auto !important;
  margin: 0 !important;
  padding: 5px 9px !important;
  background: #000000 !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#header .search input.text:focus,
#header #site_search:focus {
  border-color: #ffe14d !important;
  box-shadow: 0 0 10px rgba(255, 225, 77, 0.45) !important;
  outline: none !important;
}

#header .search .submit {
  display: inline-block !important;
  float: none !important;
  margin: 0 0 0 6px !important;
}

#header .search input.button,
#header .search input[type="submit"] {
  display: inline-block !important;
  margin: 0 !important;
  padding: 5px 12px !important;
  background: #000000 !important;
  background-image: none !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  text-shadow: none !important;
  cursor: pointer !important;
}

#header .search input.button:hover,
#header .search input[type="submit"]:hover {
  background: #ffe14d !important;
  color: #000000 !important;
}

#outer #header h2.collections {
  background: #000000 !important;
  color: #ffe14d !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
}

#outer #dashboard,
#outer #dashboard.region.own {
  margin-top: 0 !important;
  padding: 12px 10px 14px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  box-sizing: border-box !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard > .landmark,
#outer #dashboard > h4.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  border: 0 !important;
}

#outer #dashboard ul,
#outer #dashboard ul.navigation.actions {
  float: none !important;
  margin: 10px 0 0 !important;
  padding: 10px 0 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
}

#outer #dashboard ul.navigation.actions:first-of-type,
#outer #dashboard ul:first-of-type {
  margin-top: 0 !important;
  padding-top: 0 !important;
  border-top: 0 !important;
}

#outer #dashboard li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #dashboard a,
#outer #dashboard span.current,
#outer #dashboard .current {
  position: relative !important;
  display: block !important;
  padding: 3px 8px 3px 26px !important;
  background: transparent !important;
  border: 0 !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #dashboard a:before,
#outer #dashboard .current:before {
  content: "▶" !important;
  position: absolute !important;
  left: 9px !important;
  font-size: 10px !important;
  opacity: 0 !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus {
  background: transparent !important;
  color: #ffe14d !important;
  text-decoration: none !important;
}

#outer #dashboard a:hover:before,
#outer #dashboard a:focus:before {
  opacity: 1 !important;
}

#outer #dashboard .current,
#outer #dashboard span.current {
  background: #000000 !important;
  color: #ffe14d !important;
}

#outer #dashboard .current:before {
  opacity: 1 !important;
  color: #ffe14d !important;
}

#outer #dashboard .heading,
#outer #dashboard h4.heading {
  margin: 10px 0 4px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #7fe7ff !important;
  font-size: 12px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
}

#main {
  max-width: 72em !important;
  margin: 0 auto !important;
  padding: 1em 3vw 5em !important;
  border: 0 !important;
}

#outer #main .wrapper {
  display: flow-root !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
  margin-bottom: 0 !important;
  padding-bottom: 0 !important;
}

#outer #main > h2.heading,
#outer #main > .header > h2.heading {
  display: table !important;
  margin: 0.4em 0 26px !important;
  padding: 9px 22px 9px 18px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-size: 17px !important;
  line-height: 1.5 !important;
  text-align: left !important;
  letter-spacing: 0 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main > h2.heading:before {
  content: "◆  " !important;
  white-space: pre !important;
  color: #7fe7ff !important;
}

#outer #main > h2.heading a,
#outer #main > h2.heading a.tag {
  color: #ffe14d !important;
  font-size: 1em !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main h3.heading,
#outer #main h4.heading {
  color: #ffffff !important;
}

#outer #main.filtered > h2.heading {
  flex: 0 0 auto !important;
}

.preface .byline {
  text-align: center !important;
}

input,
textarea,
select,
#outer #main form input[type="text"],
#outer #main form input[type="password"],
#outer #main form input[type="email"],
#outer #main form input[type="url"],
#outer #main form input[type="search"],
#outer #main form input[type="number"],
#outer #main form input[type="date"],
#outer #main form textarea,
#outer #main form select {
  max-width: 100% !important;
  box-sizing: border-box !important;
  background: #000000 !important;
  background-image: none !important;
  color: #ffffff !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
}

input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background: #000000 !important;
  background-image: none !important;
  color: #ffffff !important;
  border-color: #ffe14d !important;
  box-shadow: 0 0 10px rgba(255, 225, 77, 0.45) !important;
  outline: none !important;
}

#outer #main select option,
select option {
  background: #0a1058 !important;
  color: #ffffff !important;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  max-width: 100% !important;
  padding: 6px 8px !important;
  background: #000000 !important;
  background-image: none !important;
  color: #ffffff !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 4px !important;
  box-shadow: none !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  cursor: pointer !important;
}

#outer input[type="file"]::file-selector-button {
  appearance: none !important;
  margin: 0 12px 0 0 !important;
  padding: 5px 14px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  cursor: pointer !important;
}

#outer input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  margin: 0 12px 0 0 !important;
  padding: 5px 14px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  cursor: pointer !important;
}

fieldset,
form dl,
fieldset fieldset,
fieldset dl dl,
.toggled form,
.dynamic form {
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main form fieldset,
#outer #main form fieldset fieldset,
#outer #main form dl,
#outer #main form dt,
#outer #main form dd,
#outer #main form .module,
#outer #main form .listbox,
#outer #main form .index,
#outer #main form .toggled,
#outer #main form .dynamic,
#outer #main form .expandable,
#outer #main form .footnote,
#outer #main form .required,
#outer #main form p,
#outer #main form ul,
#outer #main form ol,
#outer #main form li,
#outer #main form blockquote,
#outer #main form .userstuff,
#outer #main .post fieldset,
#outer #main .post dl,
#outer #main .post dt,
#outer #main .post dd,
#outer #main .post .module,
#outer #main .post p,
#outer #main .post li {
  background: transparent !important;
  background-image: none !important;
  border-color: rgba(140, 148, 216, 0.5) !important;
  box-shadow: none !important;
  color: #ffffff !important;
}

#outer #main form dt,
#outer #main form dt label,
#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main form .required,
#outer #main .post dt {
  color: #7fe7ff !important;
}

#outer #main form .heading,
#outer #main form h3,
#outer #main form h4,
#outer #main .post .heading {
  background: transparent !important;
  background-image: none !important;
  border-color: rgba(140, 148, 216, 0.5) !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-weight: normal !important;
}

#outer #main fieldset legend {
  padding: 0 6px 0 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 16px !important;
  font-weight: normal !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main fieldset legend:before {
  content: "◆ " !important;
  color: #7fe7ff !important;
}

#outer #main form label,
#outer #main fieldset label {
  color: #ffffff !important;
  cursor: pointer !important;
}

#outer #main form li.added.tag,
#outer #main li.added.tag,
li.added.tag {
  background: #000000 !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 4px !important;
  color: #ffffff !important;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #0a1058 !important;
  color: #ffffff !important;
  border-color: #f4f4f4 !important;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: #000000 !important;
  color: #ffe14d !important;
}

#outer #main .indicator,
#outer #main .filters .indicator,
#outer #main #work-filters .indicator,
#outer #main #bookmark-filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  position: relative !important;
  top: auto !important;
  left: auto !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 11px !important;
  height: 11px !important;
  min-width: 11px !important;
  min-height: 11px !important;
  max-width: 11px !important;
  max-height: 11px !important;
  margin: 0 12px 0 3px !important;
  padding: 0 !important;
  background: #000000 !important;
  background-image: none !important;
  border: 2px solid #ffffff !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: middle !important;
  transform: rotate(45deg) !important;
  cursor: pointer !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
  transform: none !important;
  width: 13px !important;
  height: 13px !important;
  min-width: 13px !important;
  min-height: 13px !important;
  max-width: 13px !important;
  max-height: 13px !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #ffe14d !important;
  border-color: #ffffff !important;
  box-shadow: 0 0 8px #ffe14d !important;
}

#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked {
  background: #ff5a6a !important;
  box-shadow: 0 0 8px #ff5a6a !important;
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
#outer #main .actions label,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .actions button,
#outer #main .pagination a,
#outer #main .pagination span,
#outer #main .button {
  position: relative !important;
  display: inline-block !important;
  float: none !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 6px 14px 6px 28px !important;
  appearance: none !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 7px !important;
  box-shadow: inset 0 0 0 1px #8c94d8, 0 0 0 2px #15152a, 3px 3px 0 2px rgba(0, 0, 0, 0.55) !important;
  box-sizing: border-box !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  line-height: 1.3 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  text-shadow: 1px 1px 0 #000000 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}

#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .actions input {
  padding-left: 14px !important;
}

#outer #main .actions a:before,
#outer #main .action:before,
#outer #main button:before,
#outer #main .navigation a:before {
  content: "▶" !important;
  position: absolute !important;
  left: 10px !important;
  top: 50% !important;
  margin-top: -0.6em !important;
  font-size: 10px !important;
  line-height: 1.2em !important;
  opacity: 0 !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:hover,
#outer #main .actions input:focus,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main button:focus,
#outer #main input[type="submit"]:hover,
#outer #main input[type="submit"]:focus,
#outer #main input[type="button"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .pagination a:hover {
  color: #ffe14d !important;
  background: linear-gradient(180deg, #3552ec 0, #1a28a8 55%, #0d1468 100%) !important;
  text-decoration: none !important;
}

#outer #main .actions a:hover:before,
#outer #main .actions a:focus:before,
#outer #main .action:hover:before,
#outer #main button:hover:before,
#outer #main button:focus:before,
#outer #main .navigation a:hover:before,
#outer #main .navigation a:focus:before {
  opacity: 1 !important;
}

#outer #main .actions li,
#outer #main .navigation li {
  margin: 0 6px 10px 0 !important;
}

#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current,
#outer #main .actions li.selected a,
#outer #main .actions .selected a {
  background: #000000 !important;
  background-image: none !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 7px !important;
  color: #ffe14d !important;
  box-shadow: inset 0 0 0 1px #55597a, 0 0 0 2px #15152a !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #ffe14d !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.4 !important;
  cursor: default !important;
  color: #a8b0e8 !important;
}

#outer #main button:disabled:hover,
#outer #main input:disabled:hover {
  color: #a8b0e8 !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
}

#outer #main fieldset legend .action {
  margin-left: 10px !important;
  padding: 3px 10px !important;
  font-size: 12px !important;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  padding: 6px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  display: block !important;
  margin: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  display: block !important;
  margin: 0 !important;
  padding: 3px 10px 3px 26px !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: transparent !important;
  color: #ffe14d !important;
}

.pagination {
  text-align: center !important;
}

#outer #main ol.pagination {
  float: none !important;
  clear: both !important;
  margin: 0 0 26px !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main ol.pagination li {
  display: inline-block !important;
  margin: 0 5px 8px 0 !important;
}

#outer #main .pagination a,
#outer #main .pagination a:link,
#outer #main .pagination a:visited,
#outer #main .pagination span {
  min-width: 40px !important;
  padding: 6px 11px !important;
  text-align: center !important;
}

#outer #main .pagination a:before {
  content: none !important;
}

#outer #main .pagination .current,
#outer #main ol.pagination .current {
  background: #000000 !important;
  background-image: none !important;
  color: #ffe14d !important;
  box-shadow: inset 0 0 0 1px #55597a, 0 0 0 2px #15152a !important;
}

#outer #main .pagination .disabled {
  color: #8088b8 !important;
  cursor: default !important;
}

#outer #main .pagination li.gap {
  color: #8088b8 !important;
}

#outer #main li.blurb {
  position: relative !important;
  display: flow-root;
  clear: both !important;
  margin: 0 0 44px !important;
  padding: 26px 26px 18px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-size: 14px !important;
  line-height: 1.6 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main li.blurb:before {
  content: "FILE" !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
}

#outer #main li.blurb:nth-child(1):before {
  content: "FILE 01" !important;
}

#outer #main li.blurb:nth-child(2):before {
  content: "FILE 02" !important;
}

#outer #main li.blurb:nth-child(3):before {
  content: "FILE 03" !important;
}

#outer #main li.blurb:nth-child(4):before {
  content: "FILE 04" !important;
}

#outer #main li.blurb:nth-child(5):before {
  content: "FILE 05" !important;
}

#outer #main li.blurb:nth-child(6):before {
  content: "FILE 06" !important;
}

#outer #main li.blurb:nth-child(7):before {
  content: "FILE 07" !important;
}

#outer #main li.blurb:nth-child(8):before {
  content: "FILE 08" !important;
}

#outer #main li.blurb:nth-child(9):before {
  content: "FILE 09" !important;
}

#outer #main li.blurb:nth-child(10):before {
  content: "FILE 10" !important;
}

#outer #main li.blurb:nth-child(11):before {
  content: "FILE 11" !important;
}

#outer #main li.blurb:nth-child(12):before {
  content: "FILE 12" !important;
}

#outer #main li.blurb:nth-child(13):before {
  content: "FILE 13" !important;
}

#outer #main li.blurb:nth-child(14):before {
  content: "FILE 14" !important;
}

#outer #main li.blurb:nth-child(15):before {
  content: "FILE 15" !important;
}

#outer #main li.blurb:nth-child(16):before {
  content: "FILE 16" !important;
}

#outer #main li.blurb:nth-child(17):before {
  content: "FILE 17" !important;
}

#outer #main li.blurb:nth-child(18):before {
  content: "FILE 18" !important;
}

#outer #main li.blurb:nth-child(19):before {
  content: "FILE 19" !important;
}

#outer #main li.blurb:nth-child(20):before {
  content: "FILE 20" !important;
}

#outer #main li.bookmark.blurb:before {
  content: "SAVE" !important;
}

#outer #main li.bookmark.blurb:nth-child(1):before {
  content: "SAVE 01" !important;
}

#outer #main li.bookmark.blurb:nth-child(2):before {
  content: "SAVE 02" !important;
}

#outer #main li.bookmark.blurb:nth-child(3):before {
  content: "SAVE 03" !important;
}

#outer #main li.bookmark.blurb:nth-child(4):before {
  content: "SAVE 04" !important;
}

#outer #main li.bookmark.blurb:nth-child(5):before {
  content: "SAVE 05" !important;
}

#outer #main li.bookmark.blurb:nth-child(6):before {
  content: "SAVE 06" !important;
}

#outer #main li.bookmark.blurb:nth-child(7):before {
  content: "SAVE 07" !important;
}

#outer #main li.bookmark.blurb:nth-child(8):before {
  content: "SAVE 08" !important;
}

#outer #main li.bookmark.blurb:nth-child(9):before {
  content: "SAVE 09" !important;
}

#outer #main li.bookmark.blurb:nth-child(10):before {
  content: "SAVE 10" !important;
}

#outer #main li.bookmark.blurb:nth-child(11):before {
  content: "SAVE 11" !important;
}

#outer #main li.bookmark.blurb:nth-child(12):before {
  content: "SAVE 12" !important;
}

#outer #main li.bookmark.blurb:nth-child(13):before {
  content: "SAVE 13" !important;
}

#outer #main li.bookmark.blurb:nth-child(14):before {
  content: "SAVE 14" !important;
}

#outer #main li.bookmark.blurb:nth-child(15):before {
  content: "SAVE 15" !important;
}

#outer #main li.bookmark.blurb:nth-child(16):before {
  content: "SAVE 16" !important;
}

#outer #main li.bookmark.blurb:nth-child(17):before {
  content: "SAVE 17" !important;
}

#outer #main li.bookmark.blurb:nth-child(18):before {
  content: "SAVE 18" !important;
}

#outer #main li.bookmark.blurb:nth-child(19):before {
  content: "SAVE 19" !important;
}

#outer #main li.bookmark.blurb:nth-child(20):before {
  content: "SAVE 20" !important;
}

#outer #main li.blurb .header,
#outer #main li.blurb .header.module {
  position: static !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main li.blurb .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main li.blurb h4.heading {
  order: 0 !important;
  flex: 1 1 18em !important;
  min-width: 0 !important;
  color: #ffffff !important;
  font-size: 14px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  text-align: left !important;
}

#outer #main li.blurb h4.heading a:first-of-type {
  display: block !important;
  margin: 0 0 1px !important;
  color: #ffe14d !important;
  font-size: 21px !important;
  line-height: 1.3 !important;
}

#outer #main li.blurb h4.heading a:first-of-type:visited {
  color: #d9c86a !important;
}

#outer #main li.blurb h4.heading a:first-of-type:hover {
  color: #ffffff !important;
}

#outer #main li.blurb h4.heading a[rel="author"] {
  display: inline !important;
  color: #7fe7ff !important;
  font-size: 14px !important;
}

#outer #main li.blurb h4.heading a[rel="author"]:hover {
  color: #ffe14d !important;
}

#outer #main li.blurb h4.heading img {
  float: left !important;
  width: 15px !important;
  height: 15px !important;
  margin: 6px 8px 0 0 !important;
}

#outer #main li.blurb .header .datetime {
  position: static !important;
  order: 1 !important;
  flex: 0 0 auto !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 0 auto !important;
  padding: 0 0 0 16px !important;
  color: #ffffff !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  text-align: right !important;
  white-space: nowrap !important;
}

#outer #main li.blurb .header .datetime:before {
  content: "SAVED  " !important;
  white-space: pre !important;
  color: #7fe7ff !important;
}

#outer #main li.blurb .header p.status {
  position: static !important;
  order: 1 !important;
  float: none !important;
  margin: 0 0 0 12px !important;
}

#outer #main li.blurb h5.fandoms {
  order: 2 !important;
  flex: 0 0 100% !important;
  margin: 6px 0 0 !important;
  color: #ffffff !important;
  font-size: 14px !important;
  font-weight: normal !important;
}

#outer #main li.blurb h5.fandoms .landmark {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 6px 0 0 !important;
  padding: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  color: #7fe7ff !important;
}

#outer #main li.blurb h5.fandoms a,
#outer #main li.blurb h5.fandoms a.tag {
  color: #ffffff !important;
  font-size: 14px !important;
  border-bottom: 1px dotted rgba(255, 255, 255, 0.6) !important;
}

#outer #main li.blurb h5.fandoms a:hover {
  color: #ffe14d !important;
  border-bottom-color: #ffe14d !important;
  background: none !important;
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
  border: 0 !important;
  box-shadow: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
}

#outer #main .blurb ul.required-tags {
  order: 3 !important;
  flex: 0 0 100% !important;
  display: block !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 12px 2px 0 !important;
  padding: 0 !important;
  color: #8c94d8 !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb ul.required-tags li:before {
  content: "[" !important;
}

#outer #main .blurb ul.required-tags li:after {
  content: "]" !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb ul.required-tags li a {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip,
#outer #main .blurb .required-tags .external-work {
  display: inline !important;
  font-size: 0 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb .required-tags .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  border: 0 !important;
  color: #ffffff !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  white-space: normal !important;
}

#outer #main .blurb .required-tags .rating-explicit .text,
#outer #main .blurb .required-tags .warning-yes .text {
  color: #ffe14d !important;
  font-weight: bold !important;
}

#outer #main li.blurb > h6.landmark.heading {
  position: static !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 12px 0 5px !important;
  padding: 10px 0 0 !important;
  clip: auto !important;
  overflow: visible !important;
  border: 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
  color: #7fe7ff !important;
  font-size: 11px !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb > ul.tags {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  column-width: auto !important;
  column-count: 2 !important;
  column-gap: 28px !important;
  list-style: none !important;
  border: 0 !important;
}

#outer #main li.blurb > ul.tags li {
  position: relative !important;
  display: block !important;
  margin: 0 !important;
  padding: 1px 0 1px 22px !important;
  line-height: 1.5 !important;
  page-break-inside: avoid !important;
}

#outer #main li.blurb > ul.tags li:before {
  content: "◇" !important;
  position: absolute !important;
  left: 2px !important;
  top: 1px !important;
  color: #8c94d8 !important;
}

#outer #main li.blurb > ul.tags li:after {
  content: none !important;
}

#outer #main li.blurb > ul.tags li.warnings:before {
  content: "!" !important;
  left: 5px !important;
  color: #ff5a6a !important;
}

#outer #main li.blurb > ul.tags li.relationships:before {
  content: none !important;
}

#outer #main li.blurb > ul.tags li.relationships a.tag:before {
  content: "♥︎" !important;
  position: absolute !important;
  left: 2px !important;
  top: 1px !important;
  color: #ff9ad8 !important;
}

#outer #main li.blurb > ul.tags li.relationships a.tag[href*="*a*"]:not([href*="*s*"]):before {
  content: "♡" !important;
  color: #ff9ad8 !important;
}

#outer #main li.blurb > ul.tags li.relationships:hover a.tag:before {
  opacity: 0 !important;
}

#outer #main li.blurb > ul.tags li.characters:before {
  content: "◆" !important;
  color: #7fe7ff !important;
}

#outer #main li.blurb > ul.tags li:hover:before {
  content: "▶" !important;
  left: 1px !important;
  color: #ffe14d !important;
}

#outer #main li.blurb > ul.tags a,
#outer #main li.blurb > ul.tags a.tag {
  display: inline !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #ffffff !important;
  font-size: 14px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main li.blurb > ul.tags li.warnings a,
#outer #main li.blurb > ul.tags li.warnings strong {
  font-weight: bold !important;
}

#outer #main li.blurb > ul.tags li.warnings a.tag[href*="No%20Archive"],
#outer #main li.blurb > ul.tags li.warnings a.tag[href*="No Archive"] {
  font-weight: normal !important;
  color: #a8b0e8 !important;
}

#outer #main li.blurb > ul.tags a:hover {
  color: #ffe14d !important;
  background: none !important;
}

#outer #main .blurb blockquote.userstuff.summary,
#outer #main .blurb .summary {
  margin: 0 !important;
  padding: 10px 16px !important;
  background: rgba(0, 0, 0, 0.5) !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 14px !important;
  font-style: normal !important;
  line-height: 1.75 !important;
}

#outer #main .blurb .summary p {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .summary p + p {
  margin-top: 0.8em !important;
}

#outer #main li.blurb ul.series {
  margin: 0 !important;
  padding: 0 !important;
  font-size: 13px !important;
}

#outer #main li.blurb ul.series li {
  display: block !important;
}

#outer #main li.blurb ul.series a {
  color: #ffe14d !important;
}

#outer #main dl.stats {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #main li.blurb dl.stats {
  display: block !important;
  margin: 14px 0 0 !important;
  padding: 10px 0 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
  font-size: 13px !important;
  line-height: 1.8 !important;
}

#outer #main dl.stats dt,
#outer #main dl.stats dd {
  display: inline-block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 5px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  white-space: nowrap !important;
  vertical-align: baseline !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main dl.stats dt {
  color: #7fe7ff !important;
  text-transform: uppercase !important;
}

#outer #main dl.stats dd {
  margin-right: 18px !important;
}

#outer #main dl.stats dd a {
  color: #ffffff !important;
  border: 0 !important;
}

#outer #main dl.stats dd a:hover {
  color: #ffe14d !important;
}

#outer #main dl.stats dt.language,
#outer #main dl.stats dt.words,
#outer #main dl.stats dt.chapters,
#outer #main dl.stats dt.comments,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dt.bookmarks,
#outer #main dl.stats dt.hits,
#outer #main dl.stats dt.published {
  display: none !important;
}

#outer #main dl.stats dd:before {
  margin-right: 7px !important;
  color: #7fe7ff !important;
}

#outer #main dl.stats dd.language:before {
  content: "LANG" !important;
}

#outer #main dl.stats dd.words:before {
  content: "EXP" !important;
}

#outer #main dl.stats dd.chapters:before {
  content: "STAGE" !important;
}

#outer #main dl.stats dd.comments:before {
  content: "TALK" !important;
}

#outer #main dl.stats dd.kudos:before {
  content: "♥︎" !important;
  color: #ff9ad8 !important;
}

#outer #main dl.stats dd.bookmarks:before {
  content: "SAVES" !important;
}

#outer #main dl.stats dd.hits:before {
  content: "HITS" !important;
}

#outer #main dl.stats dd.published:before {
  content: "BEGAN" !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dd.kudos,
#outer #main dl.stats dt.kudos {
  margin-left: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 13px !important;
  line-height: 1.8 !important;
}

#outer #main li.blurb .header,
#outer #main li.blurb .module,
#outer #main li.blurb h5.heading,
#outer #main li.blurb p.icon,
#outer #main li.blurb .footer,
#outer #main .bookmark .user .heading,
#outer #main .bookmark .user p {
  box-shadow: none !important;
}

#outer #main li.blurb hr,
#outer #main .bookmark .user hr {
  display: none !important;
}

#outer #main li.blurb ul.actions,
#outer #main li.blurb .actions,
#outer #main li.blurb .navigation.actions,
#outer #main li.blurb > form,
#outer #main li.blurb form.button_to,
#outer #main li.blurb div.button_to,
#outer #main li.blurb > p.actions {
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  text-align: right !important;
  background: transparent !important;
  border: 0 !important;
  box-sizing: border-box !important;
}

#outer #main li.blurb ul.actions li,
#outer #main li.blurb .actions li {
  position: static !important;
  float: none !important;
  display: inline-block !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 6px 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  vertical-align: top !important;
}

#outer #main li.blurb .actions a,
#outer #main li.blurb .actions input,
#outer #main li.blurb .actions button,
#outer #main li.blurb form.button_to input[type="submit"],
#outer #main li.blurb form.button_to button {
  max-width: 100% !important;
  white-space: normal !important;
  font-size: 12px !important;
}

#outer #main li.blurb h4.viewed {
  display: block !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
  text-align: left !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  clear: both !important;
  margin: 16px 0 0 !important;
  padding: 12px 0 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main .bookmark .user h5.byline {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #7fe7ff !important;
  font-size: 13px !important;
}

#outer #main .bookmark .user h5.byline a {
  color: #ffe14d !important;
}

#outer #main .bookmark .user .datetime {
  position: static !important;
  display: inline-block !important;
  float: none !important;
  margin: 0 0 0 10px !important;
  padding: 0 !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
}

#outer #main .bookmark .user > h6.landmark.heading {
  position: static !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 8px 0 2px !important;
  padding: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  border: 0 !important;
  color: #7fe7ff !important;
  font-size: 11px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
}

#outer #main .bookmark .user ul.tags {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  column-count: 1 !important;
}

#outer #main .bookmark .user ul.tags li {
  display: inline !important;
  padding: 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  margin: 4px 0 0 !important;
  padding: 8px 14px !important;
  background: rgba(0, 0, 0, 0.5) !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 6px !important;
  color: #ffffff !important;
  font-style: normal !important;
}

#outer #main .bookmark .user .userstuff p {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
}

#outer #main .bookmark p.status {
  position: static !important;
  float: right !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0 12px !important;
  padding: 0 !important;
  background: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  line-height: 1.6 !important;
}

#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0 8px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  text-indent: 0 !important;
  overflow: visible !important;
  font-size: 0 !important;
}

#outer #main .bookmark p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
  text-transform: uppercase !important;
}

#outer #main .bookmark p.status .text:before {
  content: "[" !important;
}

#outer #main .bookmark p.status .text:after {
  content: "]" !important;
}

#outer #main .bookmark p.status .rec .text {
  color: #ffe14d !important;
}

#outer #main .bookmark p.status .rec .text:before {
  content: "[★ " !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  position: relative !important;
  display: block !important;
  min-height: 56px !important;
  max-width: 100% !important;
  padding-left: 72px !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.collection.blurb .header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 52px !important;
  height: 52px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #000000 !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 7px !important;
  box-shadow: 0 0 0 2px #15152a !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  max-width: 100% !important;
  max-height: 100% !important;
  border: 0 !important;
  border-radius: 0 !important;
}

#outer #main li.user.short.blurb .header.module {
  padding-right: 7em !important;
}

#outer #main li.user.short.blurb .header.module .datetime {
  position: absolute !important;
  top: 0.3em !important;
  right: 0.5em !important;
  left: auto !important;
  white-space: nowrap !important;
}

#outer #main ul.commas li:after {
  content: ", " !important;
}

#outer #main ul.commas li:last-child:after {
  content: none !important;
}

#outer a.tag {
  background: none !important;
  border: 0 !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 1em !important;
  font-weight: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer a.tag:focus,
#outer li:hover > a.tag {
  background: none !important;
  color: #ffe14d !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main ul.work.navigation.actions {
  float: none !important;
  display: block !important;
  margin: 0 0 30px !important;
  padding: 0 !important;
  text-align: center !important;
}

#outer #main ul.work.navigation.actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main ul.work.navigation li.previous a:before,
#outer #main ul.work.navigation li.next a:before {
  opacity: 0 !important;
}

dl.meta,
#outer #main dl.meta {
  position: relative !important;
  display: flow-root !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-size: 14px !important;
}

#outer #main dl.work.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  width: 100% !important;
  max-width: 54rem !important;
  margin: 20px auto 0 !important;
  padding: 30px 28px 22px !important;
  box-sizing: border-box !important;
}

#outer #main dl.work.meta:before {
  content: "STATUS" !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
}

#outer #main dl.work.meta > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 7em !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 3px 24px 3px 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-sizing: border-box !important;
  color: #7fe7ff !important;
  font-size: 14px !important;
  text-align: left !important;
  white-space: normal !important;
}

#outer #main dl.work.meta > dd {
  grid-column: 2 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 3px 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-sizing: border-box !important;
  color: #ffffff !important;
  font-size: 14px !important;
  white-space: normal !important;
  overflow-wrap: break-word !important;
  word-break: normal !important;
}

#outer #main dl.work.meta > dt a {
  color: #7fe7ff !important;
}

#outer #main dl.work.meta > dd ul,
#outer #main dl.work.meta > dd ul.commas {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main dl.work.meta > dd ul li {
  display: inline !important;
}

#outer #main dl.work.meta > dd a,
#outer #main dl.work.meta > dd a.tag {
  color: #ffffff !important;
  border-bottom: 1px dotted rgba(255, 255, 255, 0.6) !important;
}

#outer #main dl.work.meta > dd a:hover {
  color: #ffe14d !important;
  border-bottom-color: #ffe14d !important;
}

#outer #main dl.work.meta dd.rating a[href*="Explicit"],
#outer #main dl.work.meta dd.warning a.tag {
  color: #ffe14d !important;
  font-weight: bold !important;
}

#outer #main dl.work.meta dd.warning a.tag[href*="No%20Archive"],
#outer #main dl.work.meta dd.warning a.tag[href*="No Archive"],
#outer #main dl.work.meta dd.warning a.tag[href*="Chose"],
#outer #main dl.work.meta dd.warning a.tag[href*="Choose"] {
  color: #ffffff !important;
  font-weight: normal !important;
}

#outer #main dl.work.meta dd.relationship a {
  color: #ff9ad8 !important;
  border-bottom-color: rgba(255, 154, 216, 0.6) !important;
}

#outer #main dl.work.meta dd.fandom a {
  color: #ffe14d !important;
  border-bottom-color: rgba(255, 225, 77, 0.6) !important;
}

#outer #main dl.work.meta dl.stats {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main dl.work.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dd {
  line-height: 1.9 !important;
}

#workskin {
  position: relative !important;
  width: 100% !important;
  max-width: 56rem !important;
  margin: 46px auto 2.5em !important;
  padding: 48px 7% 56px !important;
  box-sizing: border-box !important;
  background: linear-gradient(180deg, #16227c 0, #0c1350 50%, #080c38 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #f4f6ff !important;
  font-size: 16px !important;
}

#workskin:before {
  content: "STORY" !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-shadow: none !important;
}

#workskin:after {
  content: "▼" !important;
  position: absolute !important;
  right: 20px !important;
  bottom: 12px !important;
  color: #ffffff !important;
  font-size: 14px !important;
}

#outer #main .preface .title,
#outer #main .chapter .title,
#outer #main #workskin .heading,
#outer #main #workskin .module,
#outer #main .chapter,
#outer #main .chapter .preface,
#outer #main .preface,
#outer #main .preface .module,
#outer #main .afterword,
#outer #main .afterword .module {
  border-color: rgba(140, 148, 216, 0.5) !important;
}

#outer #main #workskin .preface h2.title {
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  text-align: center !important;
  font-family: "Times New Roman", Times, Georgia, serif !important;
  font-size: 40px !important;
  font-weight: bold !important;
  line-height: 1.2 !important;
  letter-spacing: 0.05em !important;
  color: #ffffff !important;
  background-image: linear-gradient(180deg, #ffffff 18%, #9fd8ff 50%, #3a6bff 88%) !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: transparent !important;
  filter: drop-shadow(3px 3px 0 #000000) !important;
}

#outer #main #workskin .preface h3.byline {
  margin: 8px 0 30px !important;
  padding: 0 !important;
  text-align: center !important;
  color: #ffffff !important;
  font-size: 15px !important;
}

#outer #main #workskin .preface h3.byline:before {
  content: "by  " !important;
  white-space: pre !important;
  color: #ffffff !important;
}

#outer #main #workskin .preface h3.byline a {
  color: #7fe7ff !important;
}

#outer #main div.notes,
#outer #main .notes.module,
#outer #main #notes,
#outer #main .preface .notes,
#outer #main .afterword .notes,
#outer #main .end.notes,
#outer #main .preface .summary,
#outer #main .afterword .summary {
  width: 100% !important;
  max-width: 52rem !important;
  margin: 0 auto 26px !important;
  padding: 12px 18px 14px !important;
  box-sizing: border-box !important;
  background: rgba(0, 0, 0, 0.5) !important;
  background-image: none !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  color: #ffffff !important;
}

#outer #main .notes .heading,
#outer #main .notes h3,
#outer #main .notes h3.heading,
#outer #main #notes .heading,
#outer #main .preface .summary .heading,
#outer #main .afterword .summary .heading,
#outer #main .preface .module .heading {
  margin: 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #7fe7ff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main .notes .userstuff,
#outer #main .notes blockquote,
#outer #main .notes p,
#outer #main .preface .summary .userstuff,
#outer #main .preface .summary p,
#outer #main .afterword .summary p {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 14px !important;
  font-style: normal !important;
  line-height: 1.8 !important;
}

#outer #main .notes p + p,
#outer #main .preface .summary p + p {
  margin-top: 0.8em !important;
}

#outer #main .notes a,
#outer #main .preface .summary a {
  color: #ffe14d !important;
  text-decoration: underline !important;
}

#outer #main .notes p.jump {
  margin-top: 8px !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
}

#outer #main #workskin .chapter .preface {
  margin: 0 0 26px !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
}

#outer #main #workskin .chapter .preface h3.title {
  margin: 0 0 24px !important;
  padding: 10px 0 !important;
  background: none !important;
  border: 0 !important;
  border-top: 3px double rgba(255, 255, 255, 0.7) !important;
  border-bottom: 3px double rgba(255, 255, 255, 0.7) !important;
  text-align: center !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 18px !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main #workskin .chapter .preface h3.title a {
  color: #ffe14d !important;
  background: none !important;
  border: 0 !important;
}

#outer #main #workskin .chapter .preface h3.title:after {
  content: none !important;
}

#workskin .userstuff {
  font-family: ui-monospace, Menlo, Consolas, monospace;
  font-size: 1em;
  line-height: 2;
  color: #f4f6ff;
  text-shadow: 1px 1px 0 #000000;
}

#workskin .userstuff p {
  margin: 0 0 1.4em;
}

#workskin .userstuff a {
  color: #ffe14d;
  text-decoration: underline;
}

#workskin div.userstuff > p:first-of-type:first-letter {
  float: left;
  margin: 0.1em 0.18em 0 0;
  padding: 0;
  font-size: 3.9em;
  line-height: 0.9;
  color: #ffe14d;
  text-shadow: 3px 3px 0 #000000;
}

#workskin .userstuff hr {
  height: 1.5em;
  margin: 2em 0;
  border: 0;
  background: none;
  text-align: center;
  overflow: visible;
}

#workskin .userstuff hr:after {
  content: "◆   ◇   ◆";
  white-space: pre;
  color: #7fe7ff;
  line-height: 1.5em;
}

#workskin .userstuff blockquote {
  margin: 0 4% 1.6em;
  padding: 14px 20px;
  background: #000000;
  border: 3px solid #f4f4f4;
  border-radius: 8px;
  box-shadow: inset 0 0 0 2px #55597a;
  color: #ffffff;
  font-style: normal;
}

#workskin .userstuff blockquote p {
  margin: 0 0 0.9em;
}

#workskin .userstuff blockquote p:last-child {
  margin-bottom: 0;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: #000000;
  color: #7dff8a;
  border: 1px solid #8c94d8;
  border-radius: 3px;
  padding: 0.1em 0.4em;
}

#workskin .userstuff pre {
  padding: 1em 1.2em;
  overflow-x: auto;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent;
  color: #ffffff;
  border-color: #8c94d8;
}

#outer #main ul.chapter.actions {
  float: none !important;
  clear: both !important;
  display: flow-root !important;
  width: auto !important;
  margin: 0 0 2em !important;
  padding: 0 !important;
  text-align: right !important;
  border: 0 !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 !important;
}

#outer #main #feedback,
#outer #main .feedback {
  max-width: 56rem !important;
  margin: 0 auto !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback > .actions {
  float: none !important;
  display: block !important;
  margin: 0 0 10px !important;
  text-align: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main p.kudos {
  position: relative !important;
  margin: 30px 0 46px !important;
  padding: 26px 24px 18px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  line-height: 1.9 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main p.kudos:before {
  content: "♥︎  KUDOS GET!" !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ff9ad8 !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.2em !important;
  white-space: pre !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited {
  color: #7fe7ff !important;
  border: 0 !important;
  text-decoration: none !important;
}

#outer #main p.kudos a:hover {
  color: #ffe14d !important;
  background: transparent !important;
}

#outer #main #kudos_message:empty {
  display: none !important;
}

#outer #main #kudos {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main ol.thread,
#outer #main .thread,
#outer #main .thread .even,
#outer #main .thread .odd,
#outer #main ul.thread li,
#outer #main ol.thread > li:not(.comment),
#outer #main ol.comment.index,
#outer #main .comment.index,
#outer #main fieldset.comments,
#outer #main form.inbox fieldset {
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main li.comment,
#outer #main li.comment:nth-of-type(odd),
#outer #main li.comment:nth-of-type(even),
#outer #main .index li.comment,
#outer #main .inbox li.comment {
  position: relative !important;
  display: block;
  overflow: hidden !important;
  margin: 0 0 30px !important;
  padding: 16px 20px 34px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8 !important;
  color: #ffffff !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main .thread .thread li.comment {
  background-image: linear-gradient(180deg, #16227c 0, #0c1350 50%, #080c38 100%) !important;
}

#outer #main li.comment:after {
  content: "▼" !important;
  position: absolute !important;
  right: 16px !important;
  bottom: 8px !important;
  color: #ffffff !important;
  font-size: 12px !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline,
#outer #main li.comment h4.byline {
  clear: both !important;
  margin: 0 0 12px !important;
  padding: 0 0 8px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.28) !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  line-height: 1.9 !important;
}

#outer #main li.comment h4.byline > a:first-child {
  display: inline-block !important;
  margin-right: 6px !important;
  padding: 0 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-size: 14px !important;
  line-height: 1.7 !important;
}

#outer #main li.comment h4.byline > a:first-child:hover {
  color: #ffffff !important;
}

#outer #main li.comment .parent,
#outer #main li.comment .role {
  color: #a8b0e8 !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  float: right !important;
  display: inline !important;
  margin: 0 0 0 12px !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
  line-height: 2.2 !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  position: static !important;
  float: left !important;
  width: 64px !important;
  height: 64px !important;
  margin: 2px 18px 8px 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #000000 !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 7px !important;
  box-shadow: 0 0 0 2px #15152a !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img,
#outer #main li.comment .icon .icon,
#outer #main div.comment .icon .icon,
#outer #main .inbox .icon .icon {
  display: block !important;
  float: none !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main li.comment .icon a,
#outer #main div.comment .icon a,
#outer #main .inbox .icon a {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
}

#outer #main .splash .messages li.comment .icon,
#outer #main ul.abbreviated.comment li.comment .icon,
#outer #main .inbox li.comment .icon,
#outer #main form.inbox .icon,
#outer #main.inbox-show li.comment .icon {
  float: none !important;
  display: block !important;
  margin: 0 0 12px !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff {
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 14px !important;
  font-style: normal !important;
  line-height: 1.85 !important;
}

#outer #main li.comment .userstuff p {
  margin: 0 0 0.8em !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #ffffff !important;
  font-size: 14px !important;
  line-height: 1.85 !important;
}

#outer #main li.comment .userstuff a {
  color: #ffe14d !important;
  text-decoration: underline !important;
}

#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  float: none !important;
  clear: both !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
  text-align: right !important;
}

#outer #main li.comment > ul.actions li {
  margin: 6px 0 0 6px !important;
}

#outer #main li.comment > ul.actions a,
#outer #main li.comment > ul.actions input {
  padding: 4px 12px 4px 24px !important;
  font-size: 12px !important;
}

#outer #main li.comment > ul.actions a:before {
  left: 8px !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: hidden !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  display: inline-block !important;
  padding: 4px 10px !important;
  background: #000000 !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 6px !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
  vertical-align: middle !important;
}

#outer #main li.comment .replied {
  color: #ffe14d !important;
  border-color: #f4f4f4 !important;
}

#outer #main .comment .actions label {
  cursor: pointer !important;
}

#outer #main #inbox-filters label {
  color: #ffffff !important;
  cursor: pointer !important;
}

#outer #main .post.comment,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main .comment.form,
#outer #main .inbox .comment,
#outer #main .odd,
#outer #main .even {
  background: transparent !important;
  background-image: none !important;
  border-color: rgba(140, 148, 216, 0.5) !important;
  box-shadow: none !important;
}

#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset {
  position: relative !important;
  margin: 20px 0 40px !important;
  padding: 18px 22px 18px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main .post.comment h4.heading,
#outer #main form.new_comment h4.heading {
  color: #7fe7ff !important;
  font-size: 13px !important;
}

#outer #main .post.comment h4.heading .byline {
  color: #ffe14d !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .post.comment .footnote,
#outer #main .post.comment .character_counter {
  color: #a8b0e8 !important;
  font-size: 12px !important;
}

#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main .post.comment textarea {
  width: 100% !important;
  min-height: 8em !important;
  padding: 10px 12px !important;
  background: #000000 !important;
  color: #ffffff !important;
  border: 2px solid #8c94d8 !important;
  border-radius: 6px !important;
  font-size: 14px !important;
  line-height: 1.7 !important;
}

#outer #main textarea.comment_form:focus,
#outer #main .post.comment textarea:focus {
  border-color: #ffe14d !important;
}

#outer #main .post.comment p.submit {
  float: none !important;
  text-align: right !important;
}

#outer #main .post.comment,
#outer #main #add_comment,
#outer #main #add_comment_placeholder {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

#outer #main .post.comment fieldset > legend,
#outer #main form.new_comment fieldset > legend {
  width: auto !important;
  margin: 0 !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
}

#outer #main .post.comment fieldset > legend:before {
  content: none !important;
}

#outer #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  overflow: visible !important;
  max-width: 84em !important;
  column-gap: 2em !important;
}

#outer #main.filtered > * {
  flex: 0 0 100% !important;
  max-width: 100% !important;
  min-width: 0 !important;
  box-sizing: border-box !important;
}

#outer #main.filtered > h2.heading {
  flex: 0 0 auto !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index,
#outer #main.filtered > ol.work.index,
#outer #main.filtered > ul.work.index,
#outer #main.filtered > ol.bookmark.index {
  flex: 6 1 30em !important;
  order: 2 !important;
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin-top: 12px !important;
  padding-right: 0 !important;
  box-sizing: border-box !important;
}

#outer #main.filtered > .filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters,
#outer #main.filtered > form.filters {
  flex: 1 1 15em !important;
  order: 3 !important;
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin-top: 12px !important;
}

#outer #main.filtered > .pagination {
  order: 4 !important;
}

#outer #main.filtered > .pagination:first-of-type {
  order: 0 !important;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters {
  padding: 18px 16px 20px !important;
  box-sizing: border-box !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main.filtered:before,
#outer #main.filtered:after,
#outer #main form.filters:before,
#outer #main form.filters:after,
#outer #main #work-filters:before,
#outer #main #work-filters:after,
#outer #main #bookmark-filters:before,
#outer #main #bookmark-filters:after,
body:before,
body:after,
html:before,
html:after {
  content: none !important;
  display: none !important;
}

#outer #main .filters fieldset,
#outer #main .filters fieldset fieldset,
#outer #main .filters legend,
#outer #main .filters div,
#outer #main .filters p,
#outer #main .filters dl,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters ul,
#outer #main .filters ol,
#outer #main .filters li,
#outer #main .filters label,
#outer #main .filters .heading,
#outer #main .filters .expandable,
#outer #main .filters .actions,
#outer #main .filters .submit,
#outer #main .filters .group,
#outer #main .filters .module,
#outer #main #work-filters fieldset,
#outer #main #work-filters dl,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters ul,
#outer #main #work-filters li,
#outer #main #bookmark-filters fieldset,
#outer #main #bookmark-filters dl,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters li {
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  background: transparent !important;
  background-color: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
}

#outer #main .filters,
#outer #main .filters label,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters li,
#outer #main .filters span {
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
}

#outer #main .filters legend {
  display: block !important;
  width: 100% !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  color: #ffe14d !important;
  font-size: 15px !important;
}

#outer #main .filters legend:before {
  content: none !important;
}

#outer #main .filters dd.submit.actions,
#outer #main .filters p.filtered.actions {
  margin: 0 0 8px !important;
  text-align: center !important;
}

#outer #main .filters dd.submit input[type="submit"] {
  width: 100% !important;
  color: #ffe14d !important;
}

#outer #main .filters dd.submit a {
  margin-top: 8px !important;
}

#outer #main .filters dt.sort {
  margin-top: 10px !important;
  color: #7fe7ff !important;
}

#outer #main .filters select {
  width: 100% !important;
  margin-top: 4px !important;
  padding: 4px 6px !important;
  font-size: 13px !important;
}

#outer #main .filters dt.heading,
#outer #main .filters .heading,
#outer #main #work-filters .heading,
#outer #main #bookmark-filters .heading {
  margin: 16px 0 4px !important;
  padding: 10px 0 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
  color: #7fe7ff !important;
  font-size: 12px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
}

#outer #main .filters dt.heading h4,
#outer #main .filters dt.heading .heading,
#outer #main #work-filters dt.heading .heading,
#outer #main #bookmark-filters dt.heading .heading {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  display: block !important;
  margin: 8px 0 3px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  text-align: left !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-shadow: 1px 1px 0 #000000 !important;
  cursor: pointer !important;
}

#outer #main .filters .expander:before {
  content: "▸ " !important;
  position: static !important;
  opacity: 1 !important;
  color: #ffe14d !important;
}

#outer #main .filters .expander[aria-expanded="true"]:before {
  content: "▾ " !important;
}

#outer #main .filters .expander:hover {
  color: #ffffff !important;
  background: none !important;
}

#outer #main .filters li {
  display: block !important;
  margin: 0 !important;
}

#outer #main .filters label {
  position: relative !important;
  display: block !important;
  padding: 2px 0 2px 20px !important;
  text-indent: -20px !important;
  line-height: 1.5 !important;
  cursor: pointer !important;
}

#outer #main .filters dt label,
#outer #main .filters dt.search label {
  display: inline !important;
  padding: 0 !important;
  text-indent: 0 !important;
  color: #7fe7ff !important;
}

#outer #main .filters label:hover,
#outer #main .filters label:hover span {
  color: #ffe14d !important;
}

#outer #main .filters input[type="text"] {
  width: 100% !important;
  margin: 4px 0 !important;
  padding: 4px 6px !important;
  font-size: 13px !important;
}

#outer #main .filters input[type="checkbox"],
#outer #main .filters input[type="radio"] {
  text-indent: 0 !important;
}

#outer #main .filters fieldset fieldset legend {
  color: #7fe7ff !important;
  font-size: 13px !important;
  margin: 8px 0 4px !important;
}

#outer #main .narrow-shown,
#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  text-align: center !important;
}

#outer #main .narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#leave_filters {
  display: inline-block !important;
  visibility: visible !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  overflow: visible !important;
  clip: auto !important;
  opacity: 1 !important;
  text-indent: 0 !important;
  margin: 6px auto !important;
}

#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}

#outer #main [style*="display: none"],
#outer #main [style*="display:none"],
#outer #main input[type="hidden"] {
  display: none !important;
}

#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main .action.hidden,
#outer #main li.hidden:not(.narrow-shown),
#outer .actions a.hidden,
#outer a.hidden {
  display: none !important;
}

#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions,
#outer #main.stats-index h2.heading,
#outer #main.stats-index h3.heading {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  position: relative !important;
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 3rem 0 0 !important;
  padding: 22px 28px 18px !important;
  box-sizing: border-box !important;
  overflow: visible !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  font-size: 1em !important;
}

#outer #main.stats-index dl.statistics:before {
  content: "RECORDS" !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
}

#outer #main.stats-index dl.statistics dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 12px 2em 12px 0 !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2) !important;
  color: #7fe7ff !important;
  font-size: 13px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  line-height: 1 !important;
}

#outer #main.stats-index dl.statistics dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 12px 0 !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2) !important;
  color: #ffe14d !important;
  font-size: 24px !important;
  line-height: 1 !important;
  text-align: right !important;
  text-shadow: 2px 2px 0 #000000 !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: 0 !important;
}

#outer #main.stats-index dl.statistics dd:before,
#outer #main.stats-index dl.statistics .kudos:before {
  content: none !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul {
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  width: 100% !important;
  margin: 0 !important;
  padding: 12px 0 !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2) !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-size: 13px !important;
  line-height: 1.8 !important;
  text-align: left !important;
}

#outer #main.stats-index .index li a {
  color: #ffffff !important;
}

#outer #main.stats-index .index li a:hover {
  color: #ffe14d !important;
  background: transparent !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  margin: 2.2rem 0 0.4rem !important;
  padding: 0 0 6px !important;
  border: 0 !important;
  border-bottom: 3px double rgba(255, 255, 255, 0.7) !important;
  color: #ffe14d !important;
  font-size: 20px !important;
  line-height: 1.3 !important;
}

#outer #main.stats-index dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
  text-align: right !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main ul.news,
#outer #main .admin-banner,
#outer #main .social,
#outer #main .follow {
  display: none !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .latest.messages {
  order: 1 !important;
  float: none !important;
  width: 48% !important;
  margin: 16px 0 2.5em !important;
}

#outer #main .splash > .latest.messages {
  order: 2 !important;
}

#outer #main .splash > .random.readings,
#outer #main .splash > .browse {
  order: 3 !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  margin: 0 0 2.5em !important;
}

#outer #main .splash > .module,
#outer #main.home .splash .module {
  position: relative !important;
  margin-top: 16px !important;
  padding: 24px 26px 20px !important;
  box-sizing: border-box !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
}

#outer #main .splash > .module > .heading,
#outer #main.home .heading,
#outer #main.home h3.heading {
  margin: 0 0 10px !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  color: #ffe14d !important;
  font-size: 17px !important;
  font-weight: normal !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
}

#outer #main .splash .favorite ul,
#outer #main .splash .favorite li,
#outer #main .splash .favorite li a,
#outer #main.home .favorite li a {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
}

#outer #main.home .browse p,
#outer #main .splash > .module > p {
  margin: 0 0 14px !important;
  color: #a8b0e8 !important;
  font-size: 13px !important;
  line-height: 1.8 !important;
}

#outer #main.home .browse ul,
#outer #main .splash .browse ul {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  column-width: 16em !important;
  column-gap: 24px !important;
  list-style: none !important;
  border: 0 !important;
}

#outer #main.home .browse li,
#outer #main .splash .favorite ul li,
#outer #main .splash .browse ul li {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  page-break-inside: avoid !important;
}

#outer #main.home .browse li a,
#outer #main .splash .favorite ul li a,
#outer #main .splash .browse ul li a {
  position: relative !important;
  display: block !important;
  padding: 4px 8px 4px 24px !important;
  background: none !important;
  border: 0 !important;
  color: #ffffff !important;
  font-size: 14px !important;
  text-decoration: none !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main.home .browse li a:before,
#outer #main .splash .favorite ul li a:before,
#outer #main .splash .browse ul li a:before {
  content: "▶" !important;
  position: absolute !important;
  left: 6px !important;
  font-size: 11px !important;
  opacity: 0 !important;
}

#outer #main.home .browse li a:hover,
#outer #main .splash .favorite ul li a:hover,
#outer #main .splash .browse ul li a:hover {
  color: #ffe14d !important;
  background: none !important;
}

#outer #main.home .browse li a:hover:before,
#outer #main .splash .favorite ul li a:hover:before,
#outer #main .splash .browse ul li a:hover:before {
  opacity: 1 !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  width: auto !important;
  min-height: 70px !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #000000 !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 7px !important;
  box-shadow: 0 0 0 2px #15152a, 4px 4px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  max-width: 64px !important;
  max-height: 64px !important;
  border: 0 !important;
}

#outer #main .module,
#outer #main .primary.header {
  float: none !important;
}

#outer #main .skins .icon,
#outer #main li.skin .icon,
#outer #main .skin .icon img {
  display: none !important;
}

#outer #main form dd.icon,
#outer #main form p.icon {
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main form dd.icon img,
#outer #main form p.icon img {
  border: 3px solid #f4f4f4 !important;
  border-radius: 7px !important;
}

#outer .symbol.question,
#outer .symbol.question a,
#outer span.question {
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer .symbol.question a img,
#outer span.question img,
img[src*="lockblue"] {
  filter: brightness(0%) invert(90%) !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  width: 100% !important;
  margin: 2rem 0 0 !important;
  padding: 12px 24px !important;
  box-sizing: border-box !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 12px 20px 12px 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2) !important;
  color: #a8b0e8 !important;
  font-size: 13px !important;
  line-height: 1.5 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 12px 0 !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2) !important;
}

#outer #main.subscriptions-index dl.subscription.index dd form,
#outer #main.subscriptions-index dl.subscription.index dd fieldset,
#outer #main.subscriptions-index form,
#outer #main.subscriptions-index fieldset {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #ffe14d !important;
  font-size: 15px !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a:hover {
  color: #ffffff !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #7fe7ff !important;
  font-size: 13px !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 12px !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate h2.heading {
  display: block !important;
  margin: 0.8em 0 0 !important;
  padding: 0 0 8px !important;
  background: none !important;
  border: 0 !important;
  border-bottom: 3px double rgba(255, 255, 255, 0.7) !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-size: 20px !important;
}

#outer #main.works-navigate h2.heading:before {
  content: none !important;
}

#outer #main.works-navigate h2.heading a {
  color: #ffe14d !important;
}

#outer #main.works-navigate ol.chapter.index {
  margin: 18px 0 0 !important;
  padding: 10px 20px !important;
  list-style: none !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main.works-navigate ol.chapter.index li {
  position: relative !important;
  display: block !important;
  margin: 0 !important;
  padding: 10px 0 10px 22px !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.2) !important;
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li:hover:before {
  content: "▶" !important;
  position: absolute !important;
  left: 2px !important;
  font-size: 11px !important;
  color: #ffe14d !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #ffffff !important;
  font-size: 14px !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #ffe14d !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 10px !important;
  color: #a8b0e8 !important;
  font-size: 12px !important;
}

th,
thead td {
  background: transparent !important;
  color: #7fe7ff !important;
  border: 0 !important;
  border-bottom: 3px double rgba(255, 255, 255, 0.7) !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
}

td {
  background: transparent !important;
  color: #ffffff !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.15) !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox {
  position: relative !important;
  margin: 20px 0 30px !important;
  padding: 16px 20px !important;
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 5px 5px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main .listbox .index,
#outer #main .listbox .index li,
#outer #main .listbox .index li:nth-child(odd),
#outer #main .listbox .index li:nth-child(even),
#outer #main .index > li:not(.blurb):not(.comment):nth-of-type(odd),
#outer #main .index > li:not(.blurb):not(.comment):nth-of-type(even) {
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox h3.heading,
#outer #main .listbox h4.heading,
#outer #main ul.media .heading,
#outer #main .fandom.listbox .heading {
  margin: 0 0 8px !important;
  padding: 0 0 6px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid rgba(255, 255, 255, 0.28) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #ffe14d !important;
  font-size: 15px !important;
  font-weight: normal !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main .listbox .heading a {
  color: #ffe14d !important;
  background: transparent !important;
}

h4.viewed {
  background: transparent !important;
  color: #a8b0e8 !important;
}

#outer .notice,
#outer #main .notice,
#outer #main p.notice,
#outer #main ul.notice,
#outer #main div.notice,
#outer #main .flash.notice,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .footnote.notice {
  box-sizing: border-box !important;
  margin: 0 0 22px !important;
  padding: 12px 18px !important;
  background: #000000 !important;
  background-image: none !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 8px !important;
  box-shadow: inset 0 0 0 2px #55597a, 4px 4px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 14px !important;
  text-shadow: none !important;
}

#outer #main .notice li,
#outer #main .notice p {
  background: transparent !important;
  color: #ffffff !important;
}

#outer #main .notice a {
  color: #ffe14d !important;
}

#outer .caution,
#outer #main .caution,
#outer #main .flash.caution {
  background: #000000 !important;
  background-image: none !important;
  border: 3px solid #ffa24d !important;
  border-radius: 8px !important;
  box-shadow: none !important;
  color: #ffffff !important;
}

#outer .error,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .flash.error,
#outer #main .flash.alert {
  background: #000000 !important;
  background-image: none !important;
  border: 3px solid #ff5a6a !important;
  border-radius: 8px !important;
  box-shadow: none !important;
  color: #ffc4ca !important;
  font-weight: normal !important;
}

#outer #main .flash:empty,
#outer #main p.muted.notice {
  display: none !important;
}

#outer .LV_validation_message,
#outer .LV_validation_message:empty,
#outer .LV_valid {
  display: none !important;
}

#outer .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 6px 0 0 !important;
  padding: 6px 12px !important;
  background: #000000 !important;
  border: 2px solid #ff5a6a !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  color: #ffc4ca !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  text-align: left !important;
  box-sizing: border-box !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after {
  content: none !important;
  display: none !important;
}

#outer .LV_invalid_field,
#outer input.LV_invalid_field,
#outer textarea.LV_invalid_field {
  border-color: #ff5a6a !important;
}

#modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content {
  background: linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  color: #ffffff !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 24px 70px rgba(0, 0, 0, 0.8) !important;
}

#modal a,
#outer #tos_prompt a {
  color: #ffe14d !important;
  text-decoration: underline !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #0a1058 !important;
  background-image: none !important;
  border-color: #8c94d8 !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #ffffff !important;
  background: transparent !important;
  border: 0 !important;
}

#outer .mce-ico {
  filter: brightness(0%) invert(95%) !important;
}

#footer {
  position: relative !important;
  clear: both !important;
  margin: 40px 0 0 !important;
  padding: 34px 2.5em 40px !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #000000 !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 3px solid #f4f4f4 !important;
  color: #ffffff !important;
  text-align: center !important;
  opacity: 1 !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
}

#footer:before {
  content: "-  CREDITS  -" !important;
  display: block !important;
  margin: 0 0 20px !important;
  white-space: pre !important;
  color: #ffe14d !important;
  letter-spacing: 0.3em !important;
}

#footer:after {
  content: "◆  THANK YOU FOR READING  ◆" !important;
  display: block !important;
  clear: both !important;
  margin: 26px 0 0 !important;
  white-space: pre !important;
  color: #8c94d8 !important;
  letter-spacing: 0.24em !important;
}

#footer ul.navigation,
#footer .module {
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#footer ul.navigation {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: center !important;
}

#footer ul.navigation > li {
  display: block !important;
  float: none !important;
  flex: 1 1 14em !important;
  width: auto !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  margin: 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #7fe7ff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  text-transform: none !important;
}

#footer li {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#footer a,
#footer a:link,
#footer a:visited,
#footer .menu li button,
#footer li button,
#footer li input[type="submit"] {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 13px !important;
  font-weight: normal !important;
  line-height: 1.9 !important;
  text-decoration: none !important;
  text-shadow: none !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  cursor: pointer !important;
}

#footer a:hover,
#footer a:focus,
#footer li button:hover,
#footer li button:focus {
  background: transparent !important;
  color: #ffe14d !important;
}

#footer li form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: none !important;
  box-shadow: none !important;
}

#footer .menu li {
  display: block !important;
}

#outer #dashboard,
#outer #dashboard.region.own {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main > h2.heading,
#outer #main > .header > h2.heading {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main li.blurb {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

dl.meta,
#outer #main dl.meta {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main p.kudos {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main .splash > .module,
#outer #main.home .splash .module {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main li.comment,
#outer #main li.comment:nth-of-type(odd),
#outer #main li.comment:nth-of-type(even),
#outer #main .index li.comment,
#outer #main .inbox li.comment {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main.stats-index dl.statistics {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main.works-navigate ol.chapter.index {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main .thread .thread li.comment {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #16227c 0, #0c1350 50%, #080c38 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#workskin {
  background-image: linear-gradient(180deg, #16227c 0, #0c1350 50%, #080c38 100%) !important;
  background-size: auto !important;
  background-position: 0 0 !important;
  background-repeat: no-repeat !important;
}

#header h1.heading:after,
#outer #main > h2.heading,
#outer #main li.blurb:before,
#outer #main dl.work.meta:before,
#workskin:before,
#outer #main p.kudos:before,
#outer #main.stats-index dl.statistics:before {
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55) !important;
}

#outer #main li.blurb h4.heading a:first-of-type,
#outer #main .splash > .module > .heading,
#outer #main #workskin .chapter .preface h3.title {
  text-shadow: 1px 1px 0 #000000, 0 0 8px rgba(255, 225, 77, 0.55) !important;
}

#header h1.heading a {
  filter: drop-shadow(3px 3px 0 #000000) drop-shadow(0 0 14px rgba(90, 140, 255, 0.55)) drop-shadow(-2px 0 rgba(255, 70, 70, 0.45)) drop-shadow(2px 0 rgba(80, 255, 255, 0.45)) !important;
}

#outer #main li.blurb {
  transition: transform 0.12s, box-shadow 0.12s, border-color 0.12s !important;
}

#outer #main li.blurb:hover {
  border-color: #ffe14d !important;
  transform: translate(-2px, -2px) !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 2px #15152a, 7px 7px 0 2px rgba(0, 0, 0, 0.55), 0 0 22px rgba(255, 225, 77, 0.35) !important;
}

#outer #main li.blurb:hover:before {
  background: #ffe14d !important;
  border-color: #ffe14d !important;
  color: #000000 !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type {
  color: #ffffff !important;
}

#header .primary > li > a:before,
#header .primary .menu a:before,
#header ul.menu a:before,
#outer #dashboard a:before,
#outer #main .actions a:before,
#outer #main .action:before,
#outer #main button:before,
#outer #main .navigation a:before,
#outer #main .splash .favorite ul li a:before,
#outer #main .splash .browse ul li a:before {
  transform: translate(-6px, 0) !important;
  transition: transform 0.12s, opacity 0.12s !important;
}

#header .primary > li > a:hover:before,
#header .primary .dropdown:hover > a:before,
#header .primary .open > a:before,
#header .primary .menu a:hover:before,
#header ul.menu a:hover:before,
#outer #dashboard a:hover:before,
#outer #dashboard .current:before,
#outer #main .actions a:hover:before,
#outer #main .action:hover:before,
#outer #main button:hover:before,
#outer #main .navigation a:hover:before,
#outer #main .splash .favorite ul li a:hover:before,
#outer #main .splash .browse ul li a:hover:before {
  transform: translate(0, 0) !important;
}

#outer #main li.blurb > ul.tags a.tag,
#outer #dashboard a,
#header .primary > li > a {
  transition: color 0.1s !important;
}

#outer #main #kudos_message:not(:empty),
#outer #main .flash.kudos_notice,
#outer #main p.kudos_notice {
  position: relative !important;
  display: block !important;
  margin: 26px auto 30px !important;
  padding: 18px 20px 14px !important;
  max-width: 56rem !important;
  box-sizing: border-box !important;
  background: #000000 !important;
  border: 3px solid #ffe14d !important;
  border-radius: 8px !important;
  box-shadow: inset 0 0 0 2px #55597a, 0 0 22px rgba(255, 225, 77, 0.35), 4px 4px 0 2px rgba(0, 0, 0, 0.55) !important;
  color: #ffffff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 14px !important;
  line-height: 1.7 !important;
  text-align: center !important;
  text-shadow: none !important;
}

#outer #main #kudos_message:not(:empty):before,
#outer #main .flash.kudos_notice:before,
#outer #main p.kudos_notice:before {
  content: "▲  LEVEL UP!  ▲" !important;
  display: block !important;
  margin: 0 0 6px !important;
  color: #ffe14d !important;
  font-size: 18px !important;
  font-weight: bold !important;
  letter-spacing: 0.3em !important;
  white-space: pre !important;
  text-shadow: 2px 2px 0 #142090, 0 0 12px rgba(255, 225, 77, 0.6) !important;
}

#outer #main #kudos_message .notice,
#outer #main #kudos_message p {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #ffffff !important;
  text-align: center !important;
}

#outer #main #kudos_message .notice:before,
#outer #main #kudos_message p:before {
  content: none !important;
}

#outer .notice,
#outer #main .notice,
#outer #main p.notice,
#outer #main ul.notice,
#outer #main div.notice,
#outer #main .flash.notice,
#outer #main .comment_notice,
#outer #main .footnote.notice,
#outer .caution,
#outer #main .caution,
#outer #main .flash.caution,
#outer .error,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .flash.error,
#outer #main .flash.alert {
  position: relative !important;
  margin-top: 26px !important;
  padding-top: 18px !important;
}

#outer .notice:before,
#outer #main .notice:before,
#outer #main p.notice:before,
#outer #main ul.notice:before,
#outer #main div.notice:before,
#outer #main .flash.notice:before,
#outer #main .comment_notice:before,
#outer #main .footnote.notice:before {
  content: "SYSTEM" !important;
  display: block !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  text-shadow: none !important;
}

#outer .caution:before,
#outer #main .caution:before,
#outer #main .flash.caution:before {
  content: "CAUTION" !important;
  display: block !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffa24d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  text-shadow: none !important;
  border-color: #ffa24d !important;
}

#outer .error:before,
#outer #main .error:before,
#outer #main .comment_error:before,
#outer #main .kudos_error:before,
#outer #main .flash.error:before,
#outer #main .flash.alert:before {
  content: "MISS!" !important;
  display: block !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ff5a6a !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  text-shadow: none !important;
  border-color: #ff5a6a !important;
}

#outer #main #kudos_message:empty {
  display: none !important;
}

dl.meta,
#outer #main dl.meta,
#workskin,
#work-skin.wrapper,
#outer #main #work-skin {
  overflow: visible !important;
}

#work-skin.wrapper,
#outer #main #work-skin {
  display: flow-root !important;
}

#outer #main li.blurb:before,
#outer #main dl.work.meta:before,
#workskin:before,
#outer #main p.kudos:before,
#outer #main.stats-index dl.statistics:before {
  display: block !important;
  right: auto !important;
  bottom: auto !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  height: auto !important;
  margin: 0 !important;
  box-sizing: content-box !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-weight: normal !important;
  text-align: left !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
  visibility: visible !important;
  opacity: 1 !important;
  transform: none !important;
  z-index: 3 !important;
}

#outer #main li.comment:after,
#workskin:after {
  display: block !important;
  height: auto !important;
  clear: none !important;
  visibility: visible !important;
  opacity: 1 !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  line-height: 1 !important;
  z-index: 3 !important;
}

#outer #main li.blurb > h6.landmark.heading,
#outer #main li.blurb h5.fandoms .landmark,
#outer #main .bookmark .user > h6.landmark.heading {
  opacity: 1 !important;
}

#outer #main li.blurb h5.fandoms .landmark {
  font-size: 14px !important;
}

#outer #main dl.stats dt.status {
  display: none !important;
}

#outer #main dl.stats dd.status:before {
  content: "UPDATED" !important;
}

#outer #main dl.work.meta {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  grid-template-columns: none !important;
  padding: 26px 26px 18px !important;
  font-size: 14px !important;
  line-height: 1.6 !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#outer #main dl.work.meta:before {
  content: "FILE" !important;
}

#outer #main dl.work.meta > dt,
#outer #main dl.work.meta > dd {
  grid-column: auto !important;
  flex: 0 0 100% !important;
  width: 100% !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.work.meta > dt.fandom {
  display: none !important;
}

#outer #main dl.work.meta > dd.fandom {
  order: 1 !important;
}

#outer #main dl.work.meta > dd.fandom:before {
  content: "Fandoms:" !important;
  margin-right: 6px !important;
  color: #7fe7ff !important;
}

#outer #main dl.work.meta > dd.fandom ul {
  display: inline !important;
}

#outer #main dl.work.meta dd.fandom a {
  color: #ffffff !important;
  border-bottom: 1px dotted rgba(255, 255, 255, 0.6) !important;
}

#outer #main dl.work.meta dd.fandom a:hover {
  color: #ffe14d !important;
  border-bottom-color: #ffe14d !important;
}

#outer #main dl.work.meta > dt.rating,
#outer #main dl.work.meta > dt.warning,
#outer #main dl.work.meta > dt.category,
#outer #main dl.work.meta > dt.language,
#outer #main dl.work.meta > dt.stats {
  display: none !important;
}

#outer #main dl.work.meta > dd.rating,
#outer #main dl.work.meta > dd.warning,
#outer #main dl.work.meta > dd.category {
  order: 2 !important;
  display: inline-block !important;
  flex: 0 0 auto !important;
  width: auto !important;
  margin: 6px 12px 2px 0 !important;
  color: #8c94d8 !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
}

#outer #main dl.work.meta > dd.rating:before,
#outer #main dl.work.meta > dd.warning:before,
#outer #main dl.work.meta > dd.category:before {
  content: "[" !important;
}

#outer #main dl.work.meta > dd.rating:after,
#outer #main dl.work.meta > dd.warning:after,
#outer #main dl.work.meta > dd.category:after {
  content: "]" !important;
}

#outer #main dl.work.meta > dd.rating ul,
#outer #main dl.work.meta > dd.warning ul,
#outer #main dl.work.meta > dd.category ul,
#outer #main dl.work.meta > dd.rating ul li,
#outer #main dl.work.meta > dd.warning ul li,
#outer #main dl.work.meta > dd.category ul li,
#outer #main dl.work.meta > dd.fandom ul li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.work.meta > dd.rating a.tag,
#outer #main dl.work.meta > dd.warning a.tag,
#outer #main dl.work.meta > dd.category a.tag {
  color: #ffffff !important;
  font-size: 12px !important;
  border-bottom: 0 !important;
}

#outer #main dl.work.meta dd.rating a.tag[href*="Explicit"],
#outer #main dl.work.meta dd.warning a.tag {
  color: #ffe14d !important;
  font-weight: bold !important;
}

#outer #main dl.work.meta dd.warning a.tag[href*="No%20Archive"],
#outer #main dl.work.meta dd.warning a.tag[href*="No Archive"],
#outer #main dl.work.meta dd.warning a.tag[href*="Chose"],
#outer #main dl.work.meta dd.warning a.tag[href*="Choose"] {
  color: #ffffff !important;
  font-weight: normal !important;
}

#outer #main dl.work.meta > dd.rating a.tag:hover,
#outer #main dl.work.meta > dd.warning a.tag:hover,
#outer #main dl.work.meta > dd.category a.tag:hover {
  color: #ffe14d !important;
}

#outer #main dl.work.meta > dt.relationship,
#outer #main dl.work.meta > dt.character,
#outer #main dl.work.meta > dt.freeform {
  order: 3 !important;
  display: block !important;
  flex: 0 0 100% !important;
  width: 100% !important;
  min-width: 0 !important;
  margin: 12px 0 5px !important;
  padding: 10px 0 0 !important;
  border: 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
  color: #7fe7ff !important;
  font-size: 0 !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
}

#outer #main dl.work.meta > dt.relationship:before,
#outer #main dl.work.meta > dt.character:before,
#outer #main dl.work.meta > dt.freeform:before {
  content: "TAGS" !important;
  font-size: 11px !important;
}

#outer #main dl.work.meta > dt.relationship ~ dt.character,
#outer #main dl.work.meta > dt.relationship ~ dt.freeform,
#outer #main dl.work.meta > dt.character ~ dt.freeform {
  display: none !important;
}

#outer #main dl.work.meta > dd.relationship,
#outer #main dl.work.meta > dd.character,
#outer #main dl.work.meta > dd.freeform {
  order: 3 !important;
  margin: 0 0 2px !important;
}

#outer #main dl.work.meta > dd.relationship ul,
#outer #main dl.work.meta > dd.character ul,
#outer #main dl.work.meta > dd.freeform ul {
  display: block !important;
  column-width: auto !important;
  column-count: 2 !important;
  column-gap: 28px !important;
}

#outer #main dl.work.meta > dd.relationship ul li,
#outer #main dl.work.meta > dd.character ul li,
#outer #main dl.work.meta > dd.freeform ul li {
  position: relative !important;
  display: block !important;
  margin: 0 !important;
  padding: 1px 0 1px 22px !important;
  line-height: 1.5 !important;
  page-break-inside: avoid !important;
}

#outer #main dl.work.meta > dd.relationship ul li:after,
#outer #main dl.work.meta > dd.character ul li:after,
#outer #main dl.work.meta > dd.freeform ul li:after {
  content: none !important;
}

#outer #main dl.work.meta > dd.relationship ul li a.tag,
#outer #main dl.work.meta > dd.character ul li a.tag,
#outer #main dl.work.meta > dd.freeform ul li a.tag {
  color: #ffffff !important;
  font-size: 14px !important;
  border-bottom: 0 !important;
}

#outer #main dl.work.meta > dd.relationship ul li a.tag:hover,
#outer #main dl.work.meta > dd.character ul li a.tag:hover,
#outer #main dl.work.meta > dd.freeform ul li a.tag:hover {
  color: #ffe14d !important;
}

#outer #main dl.work.meta > dd.freeform ul li:before {
  content: "◇" !important;
  position: absolute !important;
  left: 2px !important;
  top: 1px !important;
  color: #8c94d8 !important;
}

#outer #main dl.work.meta > dd.character ul li:before {
  content: "◆" !important;
  position: absolute !important;
  left: 2px !important;
  top: 1px !important;
  color: #7fe7ff !important;
}

#outer #main dl.work.meta > dd.relationship ul li a.tag:before {
  content: "♥︎" !important;
  position: absolute !important;
  left: 2px !important;
  top: 1px !important;
  color: #ff9ad8 !important;
}

#outer #main dl.work.meta > dd.relationship ul li a.tag[href*="*a*"]:not([href*="*s*"]):before {
  content: "♡" !important;
}

#outer #main dl.work.meta > dd.relationship ul li:hover a.tag:before {
  opacity: 0 !important;
}

#outer #main dl.work.meta > dd.relationship ul li:hover:before,
#outer #main dl.work.meta > dd.character ul li:hover:before,
#outer #main dl.work.meta > dd.freeform ul li:hover:before {
  content: "▶" !important;
  position: absolute !important;
  left: 1px !important;
  top: 1px !important;
  color: #ffe14d !important;
}

#outer #main dl.work.meta > dt.series,
#outer #main dl.work.meta > dt.collections {
  order: 4 !important;
  flex: 0 0 auto !important;
  width: auto !important;
  margin: 10px 8px 0 0 !important;
  color: #7fe7ff !important;
  font-size: 12px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
}

#outer #main dl.work.meta > dd.series,
#outer #main dl.work.meta > dd.collections {
  order: 4 !important;
  flex: 1 1 80% !important;
  width: auto !important;
  margin: 10px 0 0 !important;
  font-size: 13px !important;
}

#outer #main dl.work.meta > dd.series a,
#outer #main dl.work.meta > dd.collections a {
  color: #ffe14d !important;
  border-bottom: 0 !important;
}

#outer #main dl.work.meta > dd.series a:hover,
#outer #main dl.work.meta > dd.collections a:hover {
  color: #ffffff !important;
}

#outer #main dl.work.meta > dd.language,
#outer #main dl.work.meta > dd.stats {
  order: 5 !important;
  margin: 14px 0 0 !important;
  padding: 10px 0 0 !important;
  border-top: 2px solid rgba(255, 255, 255, 0.28) !important;
  font-size: 13px !important;
  line-height: 1.8 !important;
}

#outer #main dl.work.meta > dd.language {
  flex: 0 0 auto !important;
  width: auto !important;
  padding-right: 18px !important;
  white-space: nowrap !important;
}

#outer #main dl.work.meta > dd.language:before {
  content: "LANG" !important;
  margin-right: 7px !important;
  color: #7fe7ff !important;
}

#outer #main dl.work.meta > dd.stats {
  flex: 1 1 80% !important;
  width: auto !important;
}

#outer #main dl.work.meta dl.stats dd a {
  border-bottom: 0 !important;
}

#outer #main dl.work.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dd {
  line-height: 1.8 !important;
}

#outer #main dl.work.meta > dt.original_creators,
#outer #main dl.work.meta > dd.original_creators,
#outer #main dl.work.meta > dt.ip,
#outer #main dl.work.meta > dd.ip,
#outer #main dl.work.meta > dt.akismet,
#outer #main dl.work.meta > dd.akismet,
#outer #main dl.work.meta > dt.limit,
#outer #main dl.work.meta > dd.limit,
#outer #main dl.work.meta > dt.gift,
#outer #main dl.work.meta > dd.gift {
  order: 6 !important;
}

#header {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(#ffffff, #ffffff), linear-gradient(#ffffff, #ffffff), linear-gradient(#9fd8ff, #9fd8ff), linear-gradient(#ffffff, #ffffff), linear-gradient(#ffe14d, #ffe14d), linear-gradient(#ffffff, #ffffff), linear-gradient(#9fd8ff, #9fd8ff), linear-gradient(#ffffff, #ffffff), linear-gradient(180deg, #000000 0, #050a38 55%, #16279e 100%) !important;
  background-size: 100% 4px, 3px 3px, 2px 2px, 3px 3px, 2px 2px, 3px 3px, 2px 2px, 2px 2px, 2px 2px, auto !important;
  background-position: 0 0, 8% 22%, 19% 58%, 31% 14%, 64% 30%, 78% 12%, 88% 52%, 95% 24%, 45% 8%, 0 0 !important;
  background-repeat: repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat !important;
}

#header .primary {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#header .primary .menu,
#header ul.menu,
#header #greeting .menu {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#small_login {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#workskin {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #16227c 0, #0c1350 50%, #080c38 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main .actions a,
#outer #main .actions input,
#outer #main .action,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .actions button,
#outer #main .pagination a {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .actions button:hover,
#outer #main .pagination a:hover,
#outer #main .actions a:focus,
#outer #main button:focus,
#outer #main input[type="button"]:focus,
#outer #main .navigation button:focus,
#outer #main .actions button:focus {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #3552ec 0, #1a28a8 55%, #0d1468 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer input[type="file"]::file-selector-button {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
}

#outer #main button:disabled:hover,
#outer #main input:disabled:hover {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-repeat: repeat, no-repeat !important;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul li,
#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%) !important;
  background-size: 100% 4px !important;
  background-repeat: repeat !important;
}

#header .primary .menu,
#header ul.menu {
  top: 100% !important;
  margin-top: 12px !important;
}

#header #greeting .menu {
  top: 100% !important;
  margin-top: 8px !important;
}

#header .primary .menu:before,
#header ul.menu:before,
#header #greeting .menu:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  top: -16px !important;
  height: 18px !important;
  background: transparent !important;
}

#header .primary > li > a,
#header .primary .menu a,
#header ul.menu a,
#header #greeting ul.user > li > a,
#header #login p.user a,
#header #greeting button,
#header #greeting input[type="submit"],
#outer #dashboard a,
#outer #dashboard span.current,
#outer #dashboard .current,
#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
#outer #main .actions label,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .actions button,
#outer #main .pagination a,
#outer #main .pagination span,
#outer #main .button,
#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55), 1px 1px 0 #000000 !important;
}

#header .primary > li > a:hover,
#header .primary > li > a:focus,
#header .primary .dropdown:hover > a,
#header .primary .open > a,
#header .primary .menu a:hover,
#header ul.menu a:hover,
#header #greeting ul.user > li > a:hover,
#header #login p.user a:hover,
#header #greeting button:hover,
#header #greeting input[type="submit"]:hover,
#outer #dashboard a:hover,
#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .actions label:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .actions button:hover,
#outer #main .pagination a:hover,
#outer #main .button:hover,
#outer #main .filters .expander:hover,
#outer #main #work-filters .expander:hover,
#outer #main #bookmark-filters .expander:hover {
  text-shadow: -1px 0 rgba(255, 70, 70, 0.8), 1px 0 rgba(80, 255, 255, 0.8), 1px 1px 0 #000000 !important;
}

#outer #main h3.heading,
#outer #main h4.heading,
#outer #main li.blurb h4.heading,
#outer #main li.comment h4.heading,
#outer #main li.comment h4.byline,
#outer #main fieldset legend,
#outer #main .listbox > .heading,
#outer #main .listbox h3.heading,
#outer #main .listbox h4.heading,
#outer #main ul.media .heading,
#outer #main .fandom.listbox .heading,
#outer #main #workskin .preface h3.byline,
#outer #main .bookmark .user h5.byline {
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55), 1px 1px 0 #000000 !important;
}

#outer #main li.blurb h4.heading a:first-of-type,
#outer #main .splash > .module > .heading,
#outer #main #workskin .chapter .preface h3.title {
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55), 1px 1px 0 #000000, 0 0 8px rgba(255, 225, 77, 0.55) !important;
}

#outer #main.stats-index dl.statistics dd {
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55), 2px 2px 0 #000000 !important;
}

#outer #main #workskin .preface h2.title {
  filter: drop-shadow(3px 3px 0 #000000) drop-shadow(-1px 0 rgba(255, 70, 70, 0.45)) drop-shadow(1px 0 rgba(80, 255, 255, 0.45)) !important;
}

#outer #main.stats-index #stat_chart,
#outer #main.stats-index .statistics.chart {
  display: block !important;
  position: relative !important;
  width: auto !important;
  height: 320px !important;
  margin: 3rem 0 2.5rem !important;
  padding: 0 !important;
  box-sizing: border-box !important;
  overflow: visible !important;
  background: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-image: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: repeat, no-repeat !important;
  border: 0 !important;
  border-radius: 9px !important;
  outline: 3px solid #f4f4f4 !important;
  outline-offset: 0 !important;
  box-shadow: inset 0 0 0 2px #8c94d8, 0 0 0 5px #15152a, 5px 5px 0 5px rgba(0, 0, 0, 0.55) !important;
}

#outer #main.stats-index #stat_chart:empty {
  visibility: hidden !important;
  background: none !important;
  outline: 0 !important;
  box-shadow: none !important;
}

#outer #main.stats-index #stat_chart:before {
  content: "CHART" !important;
  position: absolute !important;
  top: -16px !important;
  left: 20px !important;
  z-index: 1 !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55) !important;
}

#outer #main.stats-index #stat_chart > div,
#outer #main.stats-index #stat_chart > div > div {
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

svg > rect,
#stat_chart svg > rect {
  display: none !important;
}

#stat_chart svg rect[fill="#ffffff"] {
  opacity: 0 !important;
}

#stat_chart svg text {
  fill: #7fe7ff !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 11px !important;
  text-shadow: 1px 1px 0 #000000 !important;
}

#stat_chart svg text[fill="#222222"] {
  fill: #ffffff !important;
  letter-spacing: -0.04em !important;
}

#stat_chart svg text[fill="#444444"] {
  fill: #7fe7ff !important;
}

#stat_chart svg text[font-weight="bold"] {
  fill: #ffe14d !important;
  font-size: 13px !important;
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55), 1px 1px 0 #000000 !important;
}

#stat_chart svg rect[fill="#993333"] {
  fill: #ffe14d !important;
  stroke: #15152a !important;
  stroke-width: 2px !important;
}

#stat_chart svg rect[fill="#cccccc"] {
  fill: rgba(255, 255, 255, 0.28) !important;
}

#stat_chart svg rect[fill="#ebebeb"] {
  display: none !important;
}

#stat_chart svg rect[fill="#333333"] {
  fill: #f4f4f4 !important;
}

#stat_chart svg > g:last-child path {
  fill: #000000 !important;
  stroke: #f4f4f4 !important;
  stroke-width: 2px !important;
}

#stat_chart svg > g:last-child text {
  fill: #ffffff !important;
  font-size: 12px !important;
}

#stat_chart svg > g:last-child text[font-weight="bold"],
#stat_chart svg > g:last-child tspan[font-weight="bold"] {
  fill: #ffe14d !important;
}

#outer #main.stats-index img.statistics.chart {
  display: block !important;
  max-width: 100% !important;
  margin: 3rem 0 2.5rem !important;
  border: 3px solid #f4f4f4 !important;
  border-radius: 9px !important;
}

#outer #main .draft,
#outer #main .draft.work,
#outer #main #previewpane .draft,
#outer #main li.blurb.draft {
  background: transparent !important;
  opacity: 1 !important;
  border: 0 !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  box-shadow: none !important;
}

#outer #main .chapter.draft,
#outer #main #workskin .chapter.draft,
#outer #main #previewpane .chapter.draft {
  position: relative !important;
  margin: 0 0 34px !important;
  padding: 30px 24px 4px !important;
  background: rgba(0, 0, 0, 0.32) !important;
  background-image: none !important;
  border: 2px dashed #ffe14d !important;
  border-radius: 9px !important;
  box-shadow: none !important;
  opacity: 1 !important;
  color: #f4f6ff !important;
}

#outer #main .chapter.draft:before,
#outer #main #workskin .chapter.draft:before,
#outer #main #previewpane .chapter.draft:before {
  content: "DRAFT" !important;
  position: absolute !important;
  top: -14px !important;
  right: 16px !important;
  padding: 1px 12px !important;
  background: #000000 !important;
  border: 2px solid #ffe14d !important;
  border-radius: 6px !important;
  color: #ffe14d !important;
  font-family: ui-monospace, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.24em !important;
  text-shadow: -1px 0 rgba(255, 70, 70, 0.55), 1px 0 rgba(80, 255, 255, 0.55) !important;
}

#outer #main .chapter.draft > p.notice,
#outer #main .chapter.draft > p.draft-chapter {
  margin-top: 8px !important;
}

#outer #main .chapter.draft ul.chapter.actions {
  float: none !important;
  clear: both !important;
  margin: 0 0 22px !important;
  padding: 0 !important;
  text-align: right !important;
}

#outer #main .chapter.draft ul.chapter.actions li {
  display: inline-block !important;
  margin: 0 0 6px 8px !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) {
  position: relative !important;
  padding-left: 76px !important;
  min-height: 64px !important;
  box-sizing: border-box !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) > ul.required-tags {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  display: block !important;
  width: 60px !important;
  height: 60px !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) > ul.required-tags > li {
  position: absolute !important;
  display: block !important;
  width: 28px !important;
  height: 28px !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 0 !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) > ul.required-tags > li:nth-child(1) {
  left: 0px !important;
  top: 0px !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) > ul.required-tags > li:nth-child(2) {
  left: 0px !important;
  top: 32px !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) > ul.required-tags > li:nth-child(3) {
  left: 32px !important;
  top: 0px !important;
}

#outer #main li.blurb > .header:has(> ul.required-tags) > ul.required-tags > li:nth-child(4) {
  left: 32px !important;
  top: 32px !important;
}

#outer #main .blurb ul.required-tags li:before,
#outer #main .blurb ul.required-tags li:after {
  content: none !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a:hover {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  box-shadow: none !important;
  text-decoration: none !important;
}

#outer #main .blurb ul.required-tags span.rating,
#outer #main .blurb ul.required-tags span.warnings,
#outer #main .blurb ul.required-tags span.category,
#outer #main .blurb ul.required-tags span.iswip,
#outer #main .blurb ul.required-tags span.external-work {
  position: relative !important;
  box-sizing: border-box !important;
  vertical-align: top !important;
}

#outer #main .blurb ul.required-tags span.rating:before,
#outer #main .blurb ul.required-tags span.warnings:before,
#outer #main .blurb ul.required-tags span.category:before,
#outer #main .blurb ul.required-tags span.iswip:before,
#outer #main .blurb ul.required-tags span.external-work:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  top: 0 !important;
  width: 28px !important;
  height: 28px !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 0 !important;
  border-radius: 6px !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main .blurb ul.required-tags span.rating,
#outer #main .blurb ul.required-tags span.warnings,
#outer #main .blurb ul.required-tags span.category,
#outer #main .blurb ul.required-tags span.iswip,
#outer #main .blurb ul.required-tags span.external-work {
  display: block !important;
  width: 28px !important;
  height: 28px !important;
}

#outer #main .blurb ul.required-tags .text {
  position: absolute !important;
  display: block !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(0 0 0 0) !important;
  white-space: nowrap !important;
}

#outer #main .blurb ul.required-tags li a:hover span.rating:before,
#outer #main .blurb ul.required-tags li a:hover span.warnings:before,
#outer #main .blurb ul.required-tags li a:hover span.category:before,
#outer #main .blurb ul.required-tags li a:hover span.iswip:before,
#outer #main .blurb ul.required-tags li a:hover span.external-work:before {
  border-color: #ffe14d !important;
}

#outer #main .blurb ul.required-tags span.rating:before,
#outer #main .blurb ul.required-tags span.warnings:before,
#outer #main .blurb ul.required-tags span.category:before,
#outer #main .blurb ul.required-tags span.iswip:before,
#outer #main .blurb ul.required-tags span.external-work:before {
  background: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  border: 2px solid #f4f4f4 !important;
  box-shadow: inset 0 0 0 1px #8c94d8, 0 0 0 2px #15152a, 2px 2px 0 2px rgba(0, 0, 0, 0.55) !important;
}

#outer #main .blurb ul.required-tags span.rating-explicit:before,
#outer #main .blurb ul.required-tags span.warning-yes:before {
  border-color: #ffe14d !important;
  box-shadow: inset 0 0 0 1px #c9a227, 0 0 0 2px #15152a, 2px 2px 0 2px rgba(0, 0, 0, 0.55), 0 0 10px rgba(255, 225, 77, 0.45) !important;
}

#outer #main .blurb ul.required-tags span.rating:after,
#outer #main .blurb ul.required-tags span.warnings:after,
#outer #main .blurb ul.required-tags span.category:after,
#outer #main .blurb ul.required-tags span.iswip:after,
#outer #main .blurb ul.required-tags span.external-work:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  width: 2px !important;
  height: 2px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  color: #ffffff !important;
  font-size: 0 !important;
  line-height: 0 !important;
  filter: drop-shadow(1px 1px 0 #000000) !important;
}

#outer #main .blurb ul.required-tags span.rating-general-audience:after {
  left: 6px !important;
  top: 5px !important;
  box-shadow: 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 10px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 4px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 4px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 10px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 4px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 12px 12px 0 0px currentColor, 4px 14px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 10px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.rating-teen:after {
  left: 6px !important;
  top: 5px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 6px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 6px 6px 0 0px currentColor, 8px 6px 0 0px currentColor, 6px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 6px 10px 0 0px currentColor, 8px 10px 0 0px currentColor, 6px 12px 0 0px currentColor, 8px 12px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.rating-mature:after {
  left: 5px !important;
  top: 5px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 6px 4px 0 0px currentColor, 10px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 14px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 4px 6px 0 0px currentColor, 6px 6px 0 0px currentColor, 8px 6px 0 0px currentColor, 10px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 14px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 4px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 14px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 14px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 4px 12px 0 0px currentColor, 12px 12px 0 0px currentColor, 14px 12px 0 0px currentColor, 2px 14px 0 0px currentColor, 4px 14px 0 0px currentColor, 12px 14px 0 0px currentColor, 14px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.rating-explicit:after {
  left: 6px !important;
  top: 5px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 4px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 4px 8px 0 0px currentColor, 6px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 10px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 4px 12px 0 0px currentColor, 2px 14px 0 0px currentColor, 4px 14px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 10px 14px 0 0px currentColor, 12px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.rating-notrated:after {
  left: 7px !important;
  top: 10px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 6px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 10px 4px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.warning-yes:after {
  left: 3px !important;
  top: 3px !important;
  box-shadow: 10px 2px 0 0px currentColor, 8px 4px 0 0px currentColor, 10px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 8px 6px 0 0px currentColor, 10px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 6px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 14px 8px 0 0px currentColor, 6px 10px 0 0px currentColor, 8px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 14px 10px 0 0px currentColor, 4px 12px 0 0px currentColor, 6px 12px 0 0px currentColor, 8px 12px 0 0px currentColor, 12px 12px 0 0px currentColor, 14px 12px 0 0px currentColor, 16px 12px 0 0px currentColor, 4px 14px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 10px 14px 0 0px currentColor, 12px 14px 0 0px currentColor, 14px 14px 0 0px currentColor, 16px 14px 0 0px currentColor, 2px 16px 0 0px currentColor, 4px 16px 0 0px currentColor, 6px 16px 0 0px currentColor, 8px 16px 0 0px currentColor, 12px 16px 0 0px currentColor, 14px 16px 0 0px currentColor, 16px 16px 0 0px currentColor, 18px 16px 0 0px currentColor, 2px 18px 0 0px currentColor, 4px 18px 0 0px currentColor, 6px 18px 0 0px currentColor, 8px 18px 0 0px currentColor, 10px 18px 0 0px currentColor, 12px 18px 0 0px currentColor, 14px 18px 0 0px currentColor, 16px 18px 0 0px currentColor, 18px 18px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.warning-choosenotto:after {
  left: 4px !important;
  top: 5px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 6px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 14px 4px 0 0px currentColor, 16px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 4px 6px 0 0px currentColor, 14px 6px 0 0px currentColor, 16px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 4px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 14px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 2px 14px 0 0px currentColor, 4px 14px 0 0px currentColor, 10px 14px 0 0px currentColor, 12px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.warning-no:after {
  left: 7px !important;
  top: 10px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 6px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 10px 4px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-femslash:after {
  left: 5px !important;
  top: 3px !important;
  box-shadow: 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 4px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 4px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 4px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 6px 10px 0 0px currentColor, 8px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 8px 12px 0 0px currentColor, 4px 14px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 10px 14px 0 0px currentColor, 12px 14px 0 0px currentColor, 8px 16px 0 0px currentColor, 8px 18px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-slash:after {
  left: 4px !important;
  top: 4px !important;
  box-shadow: 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 16px 2px 0 0px currentColor, 14px 4px 0 0px currentColor, 16px 4px 0 0px currentColor, 12px 6px 0 0px currentColor, 16px 6px 0 0px currentColor, 4px 8px 0 0px currentColor, 6px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 2px 14px 0 0px currentColor, 10px 14px 0 0px currentColor, 4px 16px 0 0px currentColor, 6px 16px 0 0px currentColor, 8px 16px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-het:after {
  left: 4px !important;
  top: 2px !important;
  box-shadow: 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 16px 2px 0 0px currentColor, 14px 4px 0 0px currentColor, 16px 4px 0 0px currentColor, 4px 6px 0 0px currentColor, 6px 6px 0 0px currentColor, 8px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 16px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 10px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 4px 14px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 6px 16px 0 0px currentColor, 2px 18px 0 0px currentColor, 4px 18px 0 0px currentColor, 6px 18px 0 0px currentColor, 8px 18px 0 0px currentColor, 10px 18px 0 0px currentColor, 6px 20px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-gen:after {
  left: 5px !important;
  top: 5px !important;
  box-shadow: 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 4px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 14px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 14px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 14px 10px 0 0px currentColor, 4px 12px 0 0px currentColor, 12px 12px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 10px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-multi:after {
  left: 5px !important;
  top: 5px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 6px 4px 0 0px currentColor, 10px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 14px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 4px 6px 0 0px currentColor, 6px 6px 0 0px currentColor, 10px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 14px 6px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 6px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 14px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 4px 12px 0 0px currentColor, 6px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 12px 12px 0 0px currentColor, 14px 12px 0 0px currentColor, 2px 14px 0 0px currentColor, 4px 14px 0 0px currentColor, 6px 14px 0 0px currentColor, 10px 14px 0 0px currentColor, 12px 14px 0 0px currentColor, 14px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-other:after {
  left: 5px !important;
  top: 3px !important;
  box-shadow: 4px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 6px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 10px 4px 0 0px currentColor, 4px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 4px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 4px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 6px 12px 0 0px currentColor, 8px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 8px 14px 0 0px currentColor, 4px 16px 0 0px currentColor, 6px 16px 0 0px currentColor, 8px 16px 0 0px currentColor, 10px 16px 0 0px currentColor, 12px 16px 0 0px currentColor, 8px 18px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.category-none:after {
  left: 7px !important;
  top: 10px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 2px 4px 0 0px currentColor, 4px 4px 0 0px currentColor, 6px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 10px 4px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.complete-yes:after {
  left: 3px !important;
  top: 5px !important;
  box-shadow: 18px 2px 0 0px currentColor, 16px 4px 0 0px currentColor, 18px 4px 0 0px currentColor, 14px 6px 0 0px currentColor, 16px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 14px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 4px 12px 0 0px currentColor, 6px 12px 0 0px currentColor, 8px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 6px 14px 0 0px currentColor, 8px 14px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.complete-no:after {
  left: 5px !important;
  top: 3px !important;
  box-shadow: 2px 2px 0 0px currentColor, 4px 2px 0 0px currentColor, 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 4px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 4px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 6px 8px 0 0px currentColor, 10px 8px 0 0px currentColor, 8px 10px 0 0px currentColor, 6px 12px 0 0px currentColor, 10px 12px 0 0px currentColor, 4px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 12px 14px 0 0px currentColor, 4px 16px 0 0px currentColor, 6px 16px 0 0px currentColor, 8px 16px 0 0px currentColor, 10px 16px 0 0px currentColor, 12px 16px 0 0px currentColor, 2px 18px 0 0px currentColor, 4px 18px 0 0px currentColor, 6px 18px 0 0px currentColor, 8px 18px 0 0px currentColor, 10px 18px 0 0px currentColor, 12px 18px 0 0px currentColor, 14px 18px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.external-work:after {
  left: 3px !important;
  top: 3px !important;
  box-shadow: 6px 2px 0 0px currentColor, 8px 2px 0 0px currentColor, 10px 2px 0 0px currentColor, 12px 2px 0 0px currentColor, 14px 2px 0 0px currentColor, 4px 4px 0 0px currentColor, 8px 4px 0 0px currentColor, 12px 4px 0 0px currentColor, 16px 4px 0 0px currentColor, 2px 6px 0 0px currentColor, 8px 6px 0 0px currentColor, 12px 6px 0 0px currentColor, 18px 6px 0 0px currentColor, 2px 8px 0 0px currentColor, 8px 8px 0 0px currentColor, 12px 8px 0 0px currentColor, 18px 8px 0 0px currentColor, 2px 10px 0 0px currentColor, 4px 10px 0 0px currentColor, 6px 10px 0 0px currentColor, 8px 10px 0 0px currentColor, 10px 10px 0 0px currentColor, 12px 10px 0 0px currentColor, 14px 10px 0 0px currentColor, 16px 10px 0 0px currentColor, 18px 10px 0 0px currentColor, 2px 12px 0 0px currentColor, 8px 12px 0 0px currentColor, 12px 12px 0 0px currentColor, 18px 12px 0 0px currentColor, 2px 14px 0 0px currentColor, 8px 14px 0 0px currentColor, 12px 14px 0 0px currentColor, 18px 14px 0 0px currentColor, 4px 16px 0 0px currentColor, 8px 16px 0 0px currentColor, 12px 16px 0 0px currentColor, 16px 16px 0 0px currentColor, 6px 18px 0 0px currentColor, 8px 18px 0 0px currentColor, 10px 18px 0 0px currentColor, 12px 18px 0 0px currentColor, 14px 18px 0 0px currentColor !important;
}

#outer #main .blurb ul.required-tags span.rating-notrated:after,
#outer #main .blurb ul.required-tags span.warning-no:after,
#outer #main .blurb ul.required-tags span.category-none:after {
  color: #8c94d8 !important;
}

#outer #main .blurb ul.required-tags span.rating-explicit:after,
#outer #main .blurb ul.required-tags span.warning-yes:after {
  color: #ffe14d !important;
}

#outer a.rss span,
#outer #main a.rss span {
  position: relative !important;
  display: inline-block !important;
  padding: 0 0 0 24px !important;
  background: none !important;
  background-image: none !important;
}

#outer a.rss span:before,
#outer #main a.rss span:before {
  content: "" !important;
  position: absolute !important;
  left: -2px !important;
  top: 50% !important;
  margin-top: -9px !important;
  width: 2px !important;
  height: 2px !important;
  background: transparent !important;
  box-shadow: 2px 2px 0 0px #ffe14d, 4px 2px 0 0px #ffe14d, 6px 2px 0 0px #ffe14d, 8px 4px 0 0px #ffe14d, 10px 4px 0 0px #ffe14d, 2px 6px 0 0px #ffe14d, 12px 6px 0 0px #ffe14d, 4px 8px 0 0px #ffe14d, 6px 8px 0 0px #ffe14d, 14px 8px 0 0px #ffe14d, 8px 10px 0 0px #ffe14d, 14px 10px 0 0px #ffe14d, 2px 12px 0 0px #ffe14d, 4px 12px 0 0px #ffe14d, 10px 12px 0 0px #ffe14d, 16px 12px 0 0px #ffe14d, 2px 14px 0 0px #ffe14d, 4px 14px 0 0px #ffe14d, 10px 14px 0 0px #ffe14d, 16px 14px 0 0px #ffe14d !important;
  filter: drop-shadow(1px 1px 0 #000000) !important;
}

img[src*="lockblue"],
img[src*="lockred"],
#outer #main li.blurb h4.heading img[src*="lockblue"],
#outer #main li.blurb h4.heading img[src*="lockred"] {
  display: inline-block !important;
  width: 0 !important;
  height: 0 !important;
  padding: 1px !important;
  box-sizing: content-box !important;
  border: 0 !important;
  background: transparent !important;
  float: none !important;
  filter: drop-shadow(1px 1px 0 #000000) !important;
  position: relative !important;
  top: -9px !important;
  margin: 0 18px 0 4px !important;
  vertical-align: middle !important;
}

img[src*="lockblue"] {
  box-shadow: 6px 2px 0 0px #c8ccea, 8px 2px 0 0px #c8ccea, 10px 2px 0 0px #c8ccea, 4px 4px 0 0px #c8ccea, 12px 4px 0 0px #c8ccea, 4px 6px 0 0px #c8ccea, 12px 6px 0 0px #c8ccea, 2px 8px 0 0px #ffe14d, 4px 8px 0 0px #ffe14d, 6px 8px 0 0px #ffe14d, 8px 8px 0 0px #ffe14d, 10px 8px 0 0px #ffe14d, 12px 8px 0 0px #ffe14d, 14px 8px 0 0px #ffe14d, 2px 10px 0 0px #ffe14d, 4px 10px 0 0px #ffe14d, 6px 10px 0 0px #ffe14d, 8px 10px 0 0px #ffe14d, 10px 10px 0 0px #ffe14d, 12px 10px 0 0px #ffe14d, 14px 10px 0 0px #ffe14d, 2px 12px 0 0px #ffe14d, 4px 12px 0 0px #ffe14d, 6px 12px 0 0px #ffe14d, 8px 12px 0 0px #05060f, 10px 12px 0 0px #ffe14d, 12px 12px 0 0px #ffe14d, 14px 12px 0 0px #ffe14d, 2px 14px 0 0px #ffe14d, 4px 14px 0 0px #ffe14d, 6px 14px 0 0px #ffe14d, 8px 14px 0 0px #05060f, 10px 14px 0 0px #ffe14d, 12px 14px 0 0px #ffe14d, 14px 14px 0 0px #ffe14d, 2px 16px 0 0px #c99a12, 4px 16px 0 0px #c99a12, 6px 16px 0 0px #c99a12, 8px 16px 0 0px #c99a12, 10px 16px 0 0px #c99a12, 12px 16px 0 0px #c99a12, 14px 16px 0 0px #c99a12 !important;
}

img[src*="lockred"] {
  box-shadow: 6px 2px 0 0px #c8ccea, 8px 2px 0 0px #c8ccea, 10px 2px 0 0px #c8ccea, 4px 4px 0 0px #c8ccea, 12px 4px 0 0px #c8ccea, 4px 6px 0 0px #c8ccea, 12px 6px 0 0px #c8ccea, 2px 8px 0 0px #ff5a5a, 4px 8px 0 0px #ff5a5a, 6px 8px 0 0px #ff5a5a, 8px 8px 0 0px #ff5a5a, 10px 8px 0 0px #ff5a5a, 12px 8px 0 0px #ff5a5a, 14px 8px 0 0px #ff5a5a, 2px 10px 0 0px #ff5a5a, 4px 10px 0 0px #ff5a5a, 6px 10px 0 0px #ff5a5a, 8px 10px 0 0px #ff5a5a, 10px 10px 0 0px #ff5a5a, 12px 10px 0 0px #ff5a5a, 14px 10px 0 0px #ff5a5a, 2px 12px 0 0px #ff5a5a, 4px 12px 0 0px #ff5a5a, 6px 12px 0 0px #ff5a5a, 8px 12px 0 0px #05060f, 10px 12px 0 0px #ff5a5a, 12px 12px 0 0px #ff5a5a, 14px 12px 0 0px #ff5a5a, 2px 14px 0 0px #ff5a5a, 4px 14px 0 0px #ff5a5a, 6px 14px 0 0px #ff5a5a, 8px 14px 0 0px #05060f, 10px 14px 0 0px #ff5a5a, 12px 14px 0 0px #ff5a5a, 14px 14px 0 0px #ff5a5a, 2px 16px 0 0px #b3261e, 4px 16px 0 0px #b3261e, 6px 16px 0 0px #b3261e, 8px 16px 0 0px #b3261e, 10px 16px 0 0px #b3261e, 12px 16px 0 0px #b3261e, 14px 16px 0 0px #b3261e !important;
}

#outer #main li.blurb:has(h4.heading img[src*="lockblue"]):after,
#outer #main li.blurb:has(h4.heading img[src*="lockred"]):after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: -18px !important;
  right: 42px !important;
  width: 2px !important;
  height: 2px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  clear: none !important;
  font-size: 0 !important;
  line-height: 0 !important;
  visibility: visible !important;
  background: transparent !important;
  box-shadow: 4px 2px 0 0px #f4f4f4, 6px 2px 0 0px #f4f4f4, 8px 2px 0 0px #f4f4f4, 10px 2px 0 0px #f4f4f4, 12px 2px 0 0px #f4f4f4, 14px 2px 0 0px #f4f4f4, 16px 2px 0 0px #f4f4f4, 18px 2px 0 0px #f4f4f4, 20px 2px 0 0px #f4f4f4, 2px 4px 0 0px #f4f4f4, 4px 4px 0 0px #000000, 6px 4px 0 0px #000000, 8px 4px 0 0px #000000, 10px 4px 0 0px #000000, 12px 4px 0 0px #000000, 14px 4px 0 0px #000000, 16px 4px 0 0px #000000, 18px 4px 0 0px #000000, 20px 4px 0 0px #000000, 22px 4px 0 0px #f4f4f4, 2px 6px 0 0px #f4f4f4, 4px 6px 0 0px #000000, 6px 6px 0 0px #000000, 8px 6px 0 0px #000000, 10px 6px 0 0px #c8ccea, 12px 6px 0 0px #c8ccea, 14px 6px 0 0px #c8ccea, 16px 6px 0 0px #000000, 18px 6px 0 0px #000000, 20px 6px 0 0px #000000, 22px 6px 0 0px #f4f4f4, 2px 8px 0 0px #f4f4f4, 4px 8px 0 0px #000000, 6px 8px 0 0px #000000, 8px 8px 0 0px #c8ccea, 10px 8px 0 0px #000000, 12px 8px 0 0px #000000, 14px 8px 0 0px #000000, 16px 8px 0 0px #c8ccea, 18px 8px 0 0px #000000, 20px 8px 0 0px #000000, 22px 8px 0 0px #f4f4f4, 2px 10px 0 0px #f4f4f4, 4px 10px 0 0px #000000, 6px 10px 0 0px #000000, 8px 10px 0 0px #c8ccea, 10px 10px 0 0px #000000, 12px 10px 0 0px #000000, 14px 10px 0 0px #000000, 16px 10px 0 0px #c8ccea, 18px 10px 0 0px #000000, 20px 10px 0 0px #000000, 22px 10px 0 0px #f4f4f4, 2px 12px 0 0px #f4f4f4, 4px 12px 0 0px #000000, 6px 12px 0 0px #ffe14d, 8px 12px 0 0px #ffe14d, 10px 12px 0 0px #ffe14d, 12px 12px 0 0px #ffe14d, 14px 12px 0 0px #ffe14d, 16px 12px 0 0px #ffe14d, 18px 12px 0 0px #ffe14d, 20px 12px 0 0px #000000, 22px 12px 0 0px #f4f4f4, 2px 14px 0 0px #f4f4f4, 4px 14px 0 0px #000000, 6px 14px 0 0px #ffe14d, 8px 14px 0 0px #ffe14d, 10px 14px 0 0px #ffe14d, 12px 14px 0 0px #ffe14d, 14px 14px 0 0px #ffe14d, 16px 14px 0 0px #ffe14d, 18px 14px 0 0px #ffe14d, 20px 14px 0 0px #000000, 22px 14px 0 0px #f4f4f4, 2px 16px 0 0px #f4f4f4, 4px 16px 0 0px #000000, 6px 16px 0 0px #ffe14d, 8px 16px 0 0px #ffe14d, 10px 16px 0 0px #ffe14d, 12px 16px 0 0px #05060f, 14px 16px 0 0px #ffe14d, 16px 16px 0 0px #ffe14d, 18px 16px 0 0px #ffe14d, 20px 16px 0 0px #000000, 22px 16px 0 0px #f4f4f4, 2px 18px 0 0px #f4f4f4, 4px 18px 0 0px #000000, 6px 18px 0 0px #ffe14d, 8px 18px 0 0px #ffe14d, 10px 18px 0 0px #ffe14d, 12px 18px 0 0px #05060f, 14px 18px 0 0px #ffe14d, 16px 18px 0 0px #ffe14d, 18px 18px 0 0px #ffe14d, 20px 18px 0 0px #000000, 22px 18px 0 0px #f4f4f4, 2px 20px 0 0px #f4f4f4, 4px 20px 0 0px #000000, 6px 20px 0 0px #c99a12, 8px 20px 0 0px #c99a12, 10px 20px 0 0px #c99a12, 12px 20px 0 0px #c99a12, 14px 20px 0 0px #c99a12, 16px 20px 0 0px #c99a12, 18px 20px 0 0px #c99a12, 20px 20px 0 0px #000000, 22px 20px 0 0px #f4f4f4, 2px 22px 0 0px #f4f4f4, 4px 22px 0 0px #000000, 6px 22px 0 0px #000000, 8px 22px 0 0px #000000, 10px 22px 0 0px #000000, 12px 22px 0 0px #000000, 14px 22px 0 0px #000000, 16px 22px 0 0px #000000, 18px 22px 0 0px #000000, 20px 22px 0 0px #000000, 22px 22px 0 0px #f4f4f4, 4px 24px 0 0px #f4f4f4, 6px 24px 0 0px #f4f4f4, 8px 24px 0 0px #f4f4f4, 10px 24px 0 0px #f4f4f4, 12px 24px 0 0px #f4f4f4, 14px 24px 0 0px #f4f4f4, 16px 24px 0 0px #f4f4f4, 18px 24px 0 0px #f4f4f4, 20px 24px 0 0px #f4f4f4 !important;
}

#outer #main li.blurb:has(h4.heading img[src*="lockred"]):after {
  box-shadow: 4px 2px 0 0px #f4f4f4, 6px 2px 0 0px #f4f4f4, 8px 2px 0 0px #f4f4f4, 10px 2px 0 0px #f4f4f4, 12px 2px 0 0px #f4f4f4, 14px 2px 0 0px #f4f4f4, 16px 2px 0 0px #f4f4f4, 18px 2px 0 0px #f4f4f4, 20px 2px 0 0px #f4f4f4, 2px 4px 0 0px #f4f4f4, 4px 4px 0 0px #000000, 6px 4px 0 0px #000000, 8px 4px 0 0px #000000, 10px 4px 0 0px #000000, 12px 4px 0 0px #000000, 14px 4px 0 0px #000000, 16px 4px 0 0px #000000, 18px 4px 0 0px #000000, 20px 4px 0 0px #000000, 22px 4px 0 0px #f4f4f4, 2px 6px 0 0px #f4f4f4, 4px 6px 0 0px #000000, 6px 6px 0 0px #000000, 8px 6px 0 0px #000000, 10px 6px 0 0px #c8ccea, 12px 6px 0 0px #c8ccea, 14px 6px 0 0px #c8ccea, 16px 6px 0 0px #000000, 18px 6px 0 0px #000000, 20px 6px 0 0px #000000, 22px 6px 0 0px #f4f4f4, 2px 8px 0 0px #f4f4f4, 4px 8px 0 0px #000000, 6px 8px 0 0px #000000, 8px 8px 0 0px #c8ccea, 10px 8px 0 0px #000000, 12px 8px 0 0px #000000, 14px 8px 0 0px #000000, 16px 8px 0 0px #c8ccea, 18px 8px 0 0px #000000, 20px 8px 0 0px #000000, 22px 8px 0 0px #f4f4f4, 2px 10px 0 0px #f4f4f4, 4px 10px 0 0px #000000, 6px 10px 0 0px #000000, 8px 10px 0 0px #c8ccea, 10px 10px 0 0px #000000, 12px 10px 0 0px #000000, 14px 10px 0 0px #000000, 16px 10px 0 0px #c8ccea, 18px 10px 0 0px #000000, 20px 10px 0 0px #000000, 22px 10px 0 0px #f4f4f4, 2px 12px 0 0px #f4f4f4, 4px 12px 0 0px #000000, 6px 12px 0 0px #ff5a5a, 8px 12px 0 0px #ff5a5a, 10px 12px 0 0px #ff5a5a, 12px 12px 0 0px #ff5a5a, 14px 12px 0 0px #ff5a5a, 16px 12px 0 0px #ff5a5a, 18px 12px 0 0px #ff5a5a, 20px 12px 0 0px #000000, 22px 12px 0 0px #f4f4f4, 2px 14px 0 0px #f4f4f4, 4px 14px 0 0px #000000, 6px 14px 0 0px #ff5a5a, 8px 14px 0 0px #ff5a5a, 10px 14px 0 0px #ff5a5a, 12px 14px 0 0px #ff5a5a, 14px 14px 0 0px #ff5a5a, 16px 14px 0 0px #ff5a5a, 18px 14px 0 0px #ff5a5a, 20px 14px 0 0px #000000, 22px 14px 0 0px #f4f4f4, 2px 16px 0 0px #f4f4f4, 4px 16px 0 0px #000000, 6px 16px 0 0px #ff5a5a, 8px 16px 0 0px #ff5a5a, 10px 16px 0 0px #ff5a5a, 12px 16px 0 0px #05060f, 14px 16px 0 0px #ff5a5a, 16px 16px 0 0px #ff5a5a, 18px 16px 0 0px #ff5a5a, 20px 16px 0 0px #000000, 22px 16px 0 0px #f4f4f4, 2px 18px 0 0px #f4f4f4, 4px 18px 0 0px #000000, 6px 18px 0 0px #ff5a5a, 8px 18px 0 0px #ff5a5a, 10px 18px 0 0px #ff5a5a, 12px 18px 0 0px #05060f, 14px 18px 0 0px #ff5a5a, 16px 18px 0 0px #ff5a5a, 18px 18px 0 0px #ff5a5a, 20px 18px 0 0px #000000, 22px 18px 0 0px #f4f4f4, 2px 20px 0 0px #f4f4f4, 4px 20px 0 0px #000000, 6px 20px 0 0px #b3261e, 8px 20px 0 0px #b3261e, 10px 20px 0 0px #b3261e, 12px 20px 0 0px #b3261e, 14px 20px 0 0px #b3261e, 16px 20px 0 0px #b3261e, 18px 20px 0 0px #b3261e, 20px 20px 0 0px #000000, 22px 20px 0 0px #f4f4f4, 2px 22px 0 0px #f4f4f4, 4px 22px 0 0px #000000, 6px 22px 0 0px #000000, 8px 22px 0 0px #000000, 10px 22px 0 0px #000000, 12px 22px 0 0px #000000, 14px 22px 0 0px #000000, 16px 22px 0 0px #000000, 18px 22px 0 0px #000000, 20px 22px 0 0px #000000, 22px 22px 0 0px #f4f4f4, 4px 24px 0 0px #f4f4f4, 6px 24px 0 0px #f4f4f4, 8px 24px 0 0px #f4f4f4, 10px 24px 0 0px #f4f4f4, 12px 24px 0 0px #f4f4f4, 14px 24px 0 0px #f4f4f4, 16px 24px 0 0px #f4f4f4, 18px 24px 0 0px #f4f4f4, 20px 24px 0 0px #f4f4f4 !important;
}

#outer #main li.blurb:has(h4.heading img[src*="lockblue"]) h4.heading img[src*="lockblue"],
#outer #main li.blurb:has(h4.heading img[src*="lockred"]) h4.heading img[src*="lockred"] {
  display: none !important;
}

#outer #main #workskin .preface h2.title img[src*="lockblue"],
#outer #main #workskin .preface h2.title img[src*="lockred"] {
  padding: 1.5px !important;
  top: -16px !important;
  margin: 0 28px 0 0 !important;
  filter: none !important;
}

#outer #main #workskin .preface h2.title img[src*="lockblue"] {
  box-shadow: 9px 3px 0 0px #c8ccea, 12px 3px 0 0px #c8ccea, 15px 3px 0 0px #c8ccea, 6px 6px 0 0px #c8ccea, 18px 6px 0 0px #c8ccea, 6px 9px 0 0px #c8ccea, 18px 9px 0 0px #c8ccea, 3px 12px 0 0px #ffe14d, 6px 12px 0 0px #ffe14d, 9px 12px 0 0px #ffe14d, 12px 12px 0 0px #ffe14d, 15px 12px 0 0px #ffe14d, 18px 12px 0 0px #ffe14d, 21px 12px 0 0px #ffe14d, 3px 15px 0 0px #ffe14d, 6px 15px 0 0px #ffe14d, 9px 15px 0 0px #ffe14d, 12px 15px 0 0px #ffe14d, 15px 15px 0 0px #ffe14d, 18px 15px 0 0px #ffe14d, 21px 15px 0 0px #ffe14d, 3px 18px 0 0px #ffe14d, 6px 18px 0 0px #ffe14d, 9px 18px 0 0px #ffe14d, 12px 18px 0 0px #05060f, 15px 18px 0 0px #ffe14d, 18px 18px 0 0px #ffe14d, 21px 18px 0 0px #ffe14d, 3px 21px 0 0px #ffe14d, 6px 21px 0 0px #ffe14d, 9px 21px 0 0px #ffe14d, 12px 21px 0 0px #05060f, 15px 21px 0 0px #ffe14d, 18px 21px 0 0px #ffe14d, 21px 21px 0 0px #ffe14d, 3px 24px 0 0px #c99a12, 6px 24px 0 0px #c99a12, 9px 24px 0 0px #c99a12, 12px 24px 0 0px #c99a12, 15px 24px 0 0px #c99a12, 18px 24px 0 0px #c99a12, 21px 24px 0 0px #c99a12 !important;
}

#outer #main #workskin .preface h2.title img[src*="lockred"] {
  box-shadow: 9px 3px 0 0px #c8ccea, 12px 3px 0 0px #c8ccea, 15px 3px 0 0px #c8ccea, 6px 6px 0 0px #c8ccea, 18px 6px 0 0px #c8ccea, 6px 9px 0 0px #c8ccea, 18px 9px 0 0px #c8ccea, 3px 12px 0 0px #ff5a5a, 6px 12px 0 0px #ff5a5a, 9px 12px 0 0px #ff5a5a, 12px 12px 0 0px #ff5a5a, 15px 12px 0 0px #ff5a5a, 18px 12px 0 0px #ff5a5a, 21px 12px 0 0px #ff5a5a, 3px 15px 0 0px #ff5a5a, 6px 15px 0 0px #ff5a5a, 9px 15px 0 0px #ff5a5a, 12px 15px 0 0px #ff5a5a, 15px 15px 0 0px #ff5a5a, 18px 15px 0 0px #ff5a5a, 21px 15px 0 0px #ff5a5a, 3px 18px 0 0px #ff5a5a, 6px 18px 0 0px #ff5a5a, 9px 18px 0 0px #ff5a5a, 12px 18px 0 0px #05060f, 15px 18px 0 0px #ff5a5a, 18px 18px 0 0px #ff5a5a, 21px 18px 0 0px #ff5a5a, 3px 21px 0 0px #ff5a5a, 6px 21px 0 0px #ff5a5a, 9px 21px 0 0px #ff5a5a, 12px 21px 0 0px #05060f, 15px 21px 0 0px #ff5a5a, 18px 21px 0 0px #ff5a5a, 21px 21px 0 0px #ff5a5a, 3px 24px 0 0px #b3261e, 6px 24px 0 0px #b3261e, 9px 24px 0 0px #b3261e, 12px 24px 0 0px #b3261e, 15px 24px 0 0px #b3261e, 18px 24px 0 0px #b3261e, 21px 24px 0 0px #b3261e !important;
}

#outer a.help > span.symbol.question,
#outer a.help:hover > span.symbol.question {
  position: relative !important;
  display: inline-block !important;
  width: 20px !important;
  height: 20px !important;
  box-sizing: border-box !important;
  margin: 0 0 0 4px !important;
  padding: 0 !important;
  vertical-align: middle !important;
  font-size: 0 !important;
  line-height: 0 !important;
  color: transparent !important;
  background: linear-gradient(rgba(0, 0, 0, 0.16) 50%, transparent 50%), linear-gradient(180deg, #2a44d8 0, #142090 55%, #0a1058 100%) !important;
  background-size: 100% 4px, auto !important;
  border: 2px solid #f4f4f4 !important;
  border-radius: 5px !important;
  box-shadow: 0 0 0 2px #15152a, 2px 2px 0 2px rgba(0, 0, 0, 0.55) !important;
  text-shadow: none !important;
}

#outer a.help:hover > span.symbol.question {
  border-color: #ffe14d !important;
}

#outer a.help > span.symbol.question > span {
  display: none !important;
}

#outer a.help > span.symbol.question:before {
  content: "" !important;
  position: absolute !important;
  left: 0px !important;
  top: -1px !important;
  width: 2px !important;
  height: 2px !important;
  background: transparent !important;
  box-shadow: 4px 2px 0 0px #ffe14d, 6px 2px 0 0px #ffe14d, 8px 2px 0 0px #ffe14d, 10px 2px 0 0px #ffe14d, 2px 4px 0 0px #ffe14d, 4px 4px 0 0px #ffe14d, 10px 4px 0 0px #ffe14d, 12px 4px 0 0px #ffe14d, 10px 6px 0 0px #ffe14d, 12px 6px 0 0px #ffe14d, 8px 8px 0 0px #ffe14d, 10px 8px 0 0px #ffe14d, 6px 10px 0 0px #ffe14d, 8px 10px 0 0px #ffe14d, 6px 14px 0 0px #ffe14d, 8px 14px 0 0px #ffe14d !important;
  filter: drop-shadow(1px 1px 0 #000000) !important;
}

#outer a.help.symbol.question,
#outer a.help.symbol.question:hover {
  background: none !important;
  border: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
}