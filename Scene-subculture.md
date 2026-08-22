```css

html {
  background-color: #0B0B0F !important;
  background-image: radial-gradient(circle 1px at 18px 22px, #FF0090 0 1px, transparent 2px),
    radial-gradient(circle 1px at 96px 60px, #00E5FF 0 1px, transparent 2px),
    radial-gradient(circle 1px at 150px 14px, #FFFFFF 0 1px, transparent 2px),
    radial-gradient(circle 1px at 58px 128px, #B6FF00 0 1px, transparent 2px) !important;
  background-size: 190px 160px !important;
}

body {
  background: transparent !important;
  color: #FFFFFF;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif;
}

#outer {
  background: transparent !important;
  background-image: none !important;
}

#outer .wrapper,
.wrapper {
  background: transparent !important;
  box-shadow: none !important;
}

h1,
h2,
h3 {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif;
  font-weight: normal;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: #FF0090;
}

h4,
h5,
h6,
.heading {
  color: #FFFFFF;
}

a,
a:link,
a:visited {
  color: #00E5FF;
  text-decoration: none;
}

a:hover,
a:focus {
  color: #B6FF00;
  text-decoration: none;
}

#header,
#header * {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#header {
  position: relative;
  display: flex;
  flex-direction: column;
  background-color: #0B0B0F;
  background-image: none;
  padding: 0;
  border-bottom: none;
}

#header:before,
#header:after {
  display: block;
  width: 100%;
  overflow: hidden;
  white-space: nowrap;
  text-align: center;
  padding: 7px 0;
  box-sizing: border-box;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.62em;
  font-weight: bold;
  letter-spacing: 0.22em;
  line-height: 1.6;
  color: #0B0B0F;
}

#header:before {
  content: "\2605 WELCOME 2 MY ARCHiVE \2605 BEST ViEWED iN 800x600 \2605 SiGN MY GUESTBOOK \2605 THX 4 ViSiTiNG \2605 WELCOME 2 MY ARCHiVE \2605 BEST ViEWED iN 800x600 \2605 SiGN MY GUESTBOOK \2605 THX 4 ViSiTiNG \2605 WELCOME 2 MY ARCHiVE \2605 BEST ViEWED iN 800x600 \2605 SiGN MY GUESTBOOK \2605 THX 4 ViSiTiNG \2605 WELCOME 2 MY ARCHiVE \2605 BEST ViEWED iN 800x600 \2605 SiGN MY GUESTBOOK \2605 THX 4 ViSiTiNG \2605";
  order: 0;
  background-color: #FF0090;
}

#header:after {
  content: "\2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER \2716 SLoW BURN \2716 ENEMiES 2 LoVERS \2716 HURT No CoMFoRT \2716 FLUFF 4 EVER";
  position: static;
  order: 4;
  height: auto;
  background-color: #00E5FF;
  background-image: none;
}

#header .logo,
#header img.logo,
#header .heading sup {
  display: none;
}

#header .heading {
  position: relative;
  order: 1;
  float: none;
  text-align: center;
  margin: 26px 0 20px;
  padding: 0 8px;
  background-color: transparent;
  border-top: none;
  border-bottom: none;
}

#header .heading a {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif;
  font-size: 3.2em;
  line-height: 0.98;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  color: #FF0090;
  text-shadow: -2px -2px 0 #fff, 2px -2px 0 #fff, -2px 2px 0 #fff, 2px 2px 0 #fff,
    0 -2px 0 #fff, 0 2px 0 #fff, -2px 0 0 #fff, 2px 0 0 #fff,
    6px 6px 0 #00E5FF;
  transition: color 0.15s ease, text-shadow 0.15s ease;
}

#header .heading a:hover,
#header .heading a:focus {
  color: #B6FF00;
  text-decoration: none;
  text-shadow: -2px -2px 0 #000, 2px -2px 0 #000, -2px 2px 0 #000, 2px 2px 0 #000,
    0 -2px 0 #000, 0 2px 0 #000, -2px 0 0 #000, 2px 0 0 #000,
    6px 6px 0 #FF0090;
}

#header > nav:not(#greeting),
#header nav.main {
  order: 2;
}

#header .primary,
#header ul.primary,
#header nav ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  align-content: center !important;
  justify-content: center !important;
  width: auto !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#header .primary {
  order: 2;
  background-color: #0B0B0F;
  background-image: linear-gradient(45deg, #FF0090 25%, transparent 25% 75%, #FF0090 75%),
    linear-gradient(45deg, #FF0090 25%, transparent 25% 75%, #FF0090 75%);
  background-size: 16px 16px;
  background-position: 0 0, 8px 8px;
  box-shadow: none;
  float: none;
  text-align: center;
  padding: 14px 8px;
  border-top: none;
}

#header .primary > li,
#header .primary > li.dropdown,
#header .primary > li.search {
  float: none !important;
  display: flex !important;
  align-items: center !important;
  margin: 2px !important;
  padding: 0 !important;
}

#header .primary > li > a,
#header .primary > li > span.current,
#header .primary .search input,
#header .primary .search button,
#header input#site_search {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  height: 2.85em !important;
  min-height: 0 !important;
  max-height: none !important;
  line-height: 1 !important;
  padding: 0 0.95em !important;
  border: none !important;
  box-sizing: border-box !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.66em !important;
  font-weight: bold !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
}

#header .primary .search form,
#header .primary .search form p,
#header .primary .search form fieldset {
  display: flex !important;
  align-items: stretch !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#header .primary .search input {
  align-self: stretch !important;
  margin: 0 2px 0 0 !important;
}

#header .primary > li,
#header li.dropdown,
#header #greeting li.dropdown,
#header #user_nav li.dropdown {
  position: relative !important;
}

#header li.dropdown:before,
#header #greeting li.dropdown:before,
#header #user_nav li.dropdown:before,
#header .primary > li.dropdown:before {
  content: "\0000A0" !important;
  display: block !important;
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  width: 100% !important;
  min-width: 100% !important;
  height: 22px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-size: 0 !important;
  line-height: 0 !important;
  z-index: 899 !important;
}

#header .primary ul.menu li,
#header .primary .menu li {
  display: block !important;
  margin: 0 !important;
  align-items: normal !important;
}

#header .primary > li + li:before {
  content: none;
}

#header .primary a,
#header .user a,
#header #greeting a {
  display: inline-block;
  background: transparent;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.66em;
  font-weight: bold;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: #00E5FF;
  padding: 4px 6px;
  border-bottom: 2px solid transparent;
  transition: color 0.15s ease, border-color 0.15s ease;
}

#header .primary a {
  background: #0B0B0F;
  padding: 6px 10px;
  border-bottom: none;
}

#header .primary a:hover,
#header .primary a:focus,
#header .primary .dropdown:hover > a,
#header .primary .open > a {
  background: #B6FF00;
  color: #0B0B0F;
  text-decoration: none;
  border-bottom: none;
}

#header .primary > li > ul,
#header .primary .menu,
#header .primary .dropdown-menu,
#header ul.menu,
#header #user_nav .menu {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  bottom: auto !important;
  z-index: 900 !important;
  float: none !important;
  width: auto !important;
  min-width: 100% !important;
  max-width: none !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: #16161C !important;
  background-image: none !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: 7px 7px 0 rgba(0, 229, 255, 0.55) !important;
  text-align: left !important;
  box-sizing: border-box !important;
}

#header .primary > li > ul > li,
#header .primary .menu li,
#header .primary .dropdown-menu li,
#header ul.menu li {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.3) !important;
  box-sizing: border-box !important;
}

#header .primary > li > ul > li:last-child,
#header .primary .menu li:last-child,
#header ul.menu li:last-child {
  border-bottom: none !important;
}

#header .primary > li > ul > li > a,
#header .primary .menu a,
#header .primary .dropdown-menu a,
#header ul.menu a {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.64em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
  margin: 0 !important;
  padding: 8px 14px !important;
  border: none !important;
  box-sizing: border-box !important;
}

#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: #FF0090 !important;
  color: #FFFFFF !important;
  text-decoration: none !important;
}

#header .primary > li.search,
#header .primary .search,
#header .primary .search form,
#header .primary .search fieldset,
#header .primary .search form p,
#header .primary .search form div {
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 2px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
}

#header .primary .search form,
#header .primary .search fieldset,
#header .primary .search form p {
  margin: 0 !important;
}

#header .primary .search legend {
  display: none !important;
}

#header .primary .search .tip,
#header .primary .search #site_search_tooltip,
#header .primary .search [role="tooltip"] {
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
  white-space: nowrap !important;
}

#header .primary .search .submit,
#header .primary .search .submit.actions,
#header .primary .search span.actions {
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
}

#header .search input,
#header input#site_search,
#header #site_search input,
#header .primary .search input,
#header .primary .search button {
  display: flex !important;
  float: none !important;
  align-self: auto !important;
  margin: 0 4px 0 0 !important;
  background-color: #0B0B0F !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #00E5FF !important;
}

#header .primary .search input,
#header .primary .search button,
#header input#site_search {
  display: block !important;
  text-align: center !important;
}

#header .primary .search input[type="text"],
#header .primary .search input[type="search"],
#header input#site_search {
  width: 22em !important;
  max-width: 100% !important;
  text-align: left !important;
}

#header .primary .search input[type="submit"],
#header .primary .search button {
  width: auto !important;
  margin-right: 0 !important;
  cursor: pointer !important;
}

#header li.search,
#header li.search:hover,
#header li.search:focus,
#header .search form,
#header .search form p,
#header .search fieldset {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#header .search input:hover,
#header .search input:focus,
#header #site_search input:hover,
#header #site_search input:focus,
#header .primary .search input:hover,
#header .primary .search input:focus,
#header .primary .search button:hover {
  background-color: #B6FF00 !important;
  border-color: #B6FF00 !important;
  color: #0B0B0F !important;
  outline: none !important;
}

#header #greeting,
#header #login {
  order: 3;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  position: relative;
  float: none;
  width: auto;
  margin: 0;
  padding: 11px 8px 15px;
}

#header #greeting ul.user,
#header ul.user.navigation {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  float: none;
  list-style: none;
  margin: 0 6px;
  padding: 0;
}

#header #greeting ul.user li,
#header ul.user.navigation li {
  float: none;
  margin: 0 1px;
}

#header #greeting p,
#header #login p.user.actions {
  margin: 0;
}

#header #greeting p.icon img {
  display: block;
  width: 26px;
  height: 26px;
  border: 2px solid #FF0090;
  border-radius: 0;
}

#header .clear {
  display: none;
}

#header .user {
  opacity: 0.65;
}

#header .user:hover {
  opacity: 1;
}

#header #user_nav a:hover,
#header #user_nav a:focus,
#header #user_nav .dropdown:hover > a,
#header #user_nav .open > a,
#header #greeting a:hover,
#header #greeting a:focus {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  color: #B6FF00 !important;
  text-decoration: none !important;
}

#small_login {
  background: #16161C;
  border: 3px solid #FF0090;
  border-radius: 0;
  text-align: left;
}

#outer #header h2.collections {
  order: 3 !important;
  margin: 0 !important;
  padding: 10px 8px !important;
  text-align: center !important;
  background: #FF0090 !important;
  color: #FFFFFF !important;
  border-radius: 0 !important;
}

#outer #dashboard,
#outer #dashboard.region.own,
#outer #inner #dashboard,
#dashboard,
#dashboard.region.own {
  background: #0B0B0F !important;
  background-image: none !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1em 1.2em 1.4em !important;
  box-sizing: border-box !important;
}

#dashboard,
#dashboard ul,
#dashboard li {
  background: transparent;
}

#outer #dashboard:before,
#outer #dashboard:after,
#dashboard:before,
#dashboard:after {
  display: none !important;
  content: none !important;
}

#dashboard a {
  background: transparent;
  border: none;
  color: #00E5FF;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.64em;
  font-weight: bold;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

#dashboard a:hover,
#dashboard a:focus {
  background: transparent;
  color: #B6FF00;
  text-decoration: underline;
}

#dashboard .heading,
#dashboard h4.heading,
#dashboard h4.landmark.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 3px dashed #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.64em !important;
  font-weight: bold !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  padding: 0.7em 0 0.5em !important;
  margin: 1.3em 0 0.2em !important;
}

#dashboard .heading:before,
#dashboard h4.heading:before {
  content: "\2605 ";
}

#dashboard .heading a,
#dashboard h4.heading a {
  background: transparent !important;
  color: #FF0090 !important;
}

#dashboard .current,
#dashboard span.current {
  display: block !important;
  background: #FF0090 !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.64em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.4em 0.6em !important;
}

#dashboard .current a {
  background: transparent !important;
  color: #FFFFFF !important;
}

#dashboard .actions {
  background: transparent;
  background-image: none;
  border: none;
  border-radius: 0;
  box-shadow: none;
}

#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h4.landmark.heading,
#dashboard .landmark,
#dashboard .landmark.heading,
#dashboard h4.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  font-size: 0 !important;
  line-height: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #dashboard .landmark:before,
#outer #dashboard h4.landmark.heading:before,
#dashboard .landmark:before,
#dashboard h4.landmark.heading:before {
  content: none !important;
}

#outer #dashboard ul.navigation.actions,
#outer #dashboard ul.actions,
#dashboard ul.navigation.actions,
#dashboard ul.actions {
  background: transparent !important;
  border-top: 1px solid rgba(255, 0, 144, 0.35) !important;
  margin: 1em 0 0 0 !important;
  padding: 0.7em 0 0 0 !important;
}

#outer #dashboard ul.navigation.actions:first-of-type,
#dashboard ul.navigation.actions:first-of-type {
  border-top: none !important;
  margin-top: 0 !important;
  padding-top: 0 !important;
}

#main {
  max-width: 72em;
  margin: 0 auto;
  padding: 2em 3vw 5em;
}

#outer #main .wrapper {
  display: flow-root !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  margin-bottom: 0 !important;
  padding-bottom: 0 !important;
}

#main h2.heading {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif;
  font-size: 1.9em;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  text-align: center;
  color: #FFFFFF;
  text-shadow: -1.5px -1.5px 0 #FF0090, 1.5px -1.5px 0 #FF0090,
    -1.5px 1.5px 0 #FF0090, 1.5px 1.5px 0 #FF0090,
    4px 4px 0 #000;
  margin: 0.5em 0 0.3em;
}

#main h2.heading:after {
  content: "\0000A0";
  display: block;
  font-size: 0;
  line-height: 0;
  height: 14px;
  width: 100%;
  margin: 14px 0 26px;
  background-color: #FF0090;
  background-image: linear-gradient(45deg, #0B0B0F 25%, transparent 25% 75%, #0B0B0F 75%),
    linear-gradient(45deg, #0B0B0F 25%, transparent 25% 75%, #0B0B0F 75%);
  background-size: 14px 14px;
  background-position: 0 0, 7px 7px;
}

.preface .byline {
  text-align: center;
}

#outer #main li.blurb {
  position: relative;
  display: flow-root;
  background: #FFFFFF;
  color: #101014;
  border: 3px solid #101014;
  border-radius: 0;
  box-shadow: 7px 7px 0 #FF0090;
  padding: 1.4em 1.5em 1.1em;
  margin: 0 0 2.2em;
  transition: box-shadow 0.18s ease, border-color 0.18s ease;
}

#outer #main li.blurb:hover {
  border-color: #FF0090;
  box-shadow: 7px 7px 0 #B6FF00;
}

#outer #main li.blurb:before,
#outer #main li.blurb:after,
#outer #main li.blurb dl.stats:before,
#outer #main li.blurb dl.stats:after {
  content: "\2605";
  position: absolute;
  z-index: 3;
  width: 1em;
  height: 1em;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 1.35em;
  line-height: 1;
  text-align: center;
  color: #FF0090;
  text-shadow: 2px 2px 0 #101014;
}

#outer #main li.blurb:before {
  top: 5px;
  left: 6px;
}

#outer #main li.blurb:after {
  top: 5px;
  right: 6px;
}

#outer #main li.blurb dl.stats:before {
  bottom: 4px;
  left: 5px;
}

#outer #main li.blurb dl.stats:after {
  bottom: 4px;
  right: 5px;
}

#outer #main li.blurb:hover:before,
#outer #main li.blurb:hover:after,
#outer #main li.blurb:hover dl.stats:before,
#outer #main li.blurb:hover dl.stats:after {
  color: #B6FF00;
}

#outer #main li.blurb .header,
#outer #main li.blurb .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms,
#outer #main li.blurb .module,
#outer #main li.blurb p,
#outer #main li.blurb p.icon,
#outer #main li.blurb p.stats,
#outer #main li.blurb p.status,
#outer #main li.blurb .footer,
#outer #main li.blurb blockquote,
#outer #main li.blurb hr {
  border: none !important;
  box-shadow: none !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.blurb hr {
  display: none !important;
}

#outer #main .blurb .header {
  display: flex !important;
  flex-direction: row !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  position: relative !important;
}

#outer #main .blurb .header > h4.heading,
#outer #main .blurb .header > h5.fandoms,
#outer #main .blurb .header > h4.viewed,
#outer #main .blurb .header > p.status {
  flex: 0 0 100% !important;
  max-width: 100% !important;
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
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-size: 29px !important;
  line-height: 1.12 !important;
  letter-spacing: 0.02em !important;
  text-transform: uppercase !important;
  color: #FF0090 !important;
  text-shadow: -1.5px -1.5px 0 #101014, 1.5px -1.5px 0 #101014,
    -1.5px 1.5px 0 #101014, 1.5px 1.5px 0 #101014,
    4px 4px 0 #00E5FF !important;
  margin: 0 0 9px 0 !important;
  transition: color 0.15s ease, text-shadow 0.15s ease !important;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #00E5FF !important;
  text-decoration: none !important;
  text-shadow: -1.5px -1.5px 0 #101014, 1.5px -1.5px 0 #101014,
    -1.5px 1.5px 0 #101014, 1.5px 1.5px 0 #101014,
    4px 4px 0 #FF0090 !important;
}

#outer #main .blurb h4.heading a[rel="author"] {
  display: inline-block !important;
  background: #101014 !important;
  color: #B6FF00 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  padding: 3px 7px !important;
  margin: 0 3px 3px 0 !important;
  text-decoration: none !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  background: #FF0090 !important;
  color: #FFFFFF !important;
}

#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  display: inline-block !important;
  background: #00E5FF !important;
  color: #101014 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms {
  background: transparent !important;
  margin: 2px 0 10px !important;
}

#outer #main .blurb h5.fandoms a.tag {
  padding: 3px 7px !important;
  margin: 0 3px 3px 0 !important;
}

#outer #main .blurb h5.fandoms a.tag:hover {
  background: #B6FF00 !important;
}

#outer #main .blurb .datetime {
  position: static !important;
  order: -3 !important;
  flex: 0 0 auto !important;
  display: inline-block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 0 0 auto !important;
  padding: 3px 7px !important;
  background: #101014 !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  text-align: right !important;
  line-height: 1.5 !important;
  white-space: nowrap !important;
}

#outer #main .blurb .datetime:before {
  content: "\2605\00a0";
  color: #FF0090 !important;
}

#outer #main .blurb > .header .datetime,
#outer #main .blurb > .header.module .datetime {
  max-width: 12em !important;
  white-space: nowrap !important;
}

#outer #main .blurb .user .datetime,
#outer #main .blurb .user.module .datetime,
#outer #main .blurb .user.module p.datetime {
  margin: 0.6em 0 0 0 !important;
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
}

#outer #main .blurb ul.required-tags {
  order: -4 !important;
  flex: 1 1 14em !important;
  display: block !important;
  list-style: none !important;
  margin: 0 0 0.9rem 0 !important;
  padding: 0 1em 0.8rem 0 !important;
  border-bottom: 3px dashed #101014 !important;
  min-height: 1.5em !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 5px 4px 0 !important;
  padding: 0 !important;
  line-height: 1.5 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb ul.required-tags li a {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .rating-none,
#outer #main .blurb .required-tags .complete-yes,
#outer #main .blurb .required-tags .complete-no,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .warning-choosenotto,
#outer #main .blurb .required-tags .external-work,
#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .category-gen,
#outer #main .blurb .required-tags .category-het,
#outer #main .blurb .required-tags .category-slash,
#outer #main .blurb .required-tags .category-femslash,
#outer #main .blurb .required-tags .category-multi,
#outer #main .blurb .required-tags .category-other {
  display: inline !important;
  font-size: 0 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb .required-tags .text {
  position: static !important;
  display: inline-block !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  border: 0 !important;
  margin: 0 !important;
  padding: 3px 7px !important;
  background: #101014 !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  line-height: 1.5 !important;
  white-space: normal !important;
}

#outer #main .blurb .required-tags .rating-explicit .text {
  background: #FF0034 !important;
  color: #FFFFFF !important;
}

#outer #main .blurb .required-tags .rating-mature .text {
  background: #FF6B00 !important;
  color: #101014 !important;
}

#outer #main .blurb .required-tags .rating-teen .text {
  background: #B6FF00 !important;
  color: #101014 !important;
}

#outer #main .blurb .required-tags .rating-general-audience .text {
  background: #00E5FF !important;
  color: #101014 !important;
}

#outer #main .blurb .required-tags .rating-notrated .text,
#outer #main .blurb .required-tags .rating-none .text,
#outer #main .blurb .required-tags .warning-no .text,
#outer #main .blurb .required-tags .category-none .text {
  background: #FFFFFF !important;
  color: #8A8A96 !important;
  border: 2px solid #8A8A96 !important;
  padding: 1px 5px !important;
}

#outer #main .blurb .required-tags .warning-yes .text {
  background: #FF0034 !important;
}

#outer #main .blurb .required-tags .warning-choosenotto .text {
  background: #FF0090 !important;
}

#outer #main .blurb .required-tags .category-gen .text,
#outer #main .blurb .required-tags .category-het .text,
#outer #main .blurb .required-tags .category-slash .text,
#outer #main .blurb .required-tags .category-femslash .text,
#outer #main .blurb .required-tags .category-multi .text,
#outer #main .blurb .required-tags .category-other .text {
  background: #00E5FF !important;
  color: #101014 !important;
}

#outer #main .blurb .required-tags .complete-yes .text {
  background: #101014 !important;
  color: #B6FF00 !important;
}

#outer #main .blurb .required-tags .complete-no .text {
  background: #FFFFFF !important;
  color: #101014 !important;
  border: 2px solid #101014 !important;
  padding: 1px 5px !important;
}

#outer #main .blurb ul.tags {
  margin: 0 0 0.9em !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .blurb ul.tags li {
  display: inline !important;
  margin-right: 0 !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag {
  background: none !important;
  color: #5A2B7A !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0 !important;
  text-transform: lowercase !important;
  text-decoration: none !important;
  border-bottom: 2px dotted #FF0090 !important;
}

#outer #main .blurb .tags li.relationships a {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-size: 1em !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  color: #FF0090 !important;
  border-bottom: none !important;
}

#outer #main .blurb .tags li.characters a {
  color: #101014 !important;
  border-bottom-color: #00E5FF !important;
}

#outer #main .blurb .tags li.freeforms a {
  color: #5A2B7A !important;
}

#outer #main .blurb .tags li.warnings {
  font-size: 0.7em !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 1em !important;
  font-weight: bold !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #FF0034 !important;
  border-bottom: none !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"] {
  color: #8A8A96 !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Choose"] {
  color: #FF0090 !important;
}

#outer #main ul.tags.commas > li:after,
#outer #main .blurb ul.tags > li:after,
#outer #main dl.meta dd ul.commas > li:after,
#outer #main dl.meta dd.warning > ul > li:after {
  content: "\2716" !important;
  display: inline-block !important;
  margin: 0 0.45em 0 0.5em !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  vertical-align: 2px !important;
}

#outer #main ul.tags.commas > li:last-child:after,
#outer #main .blurb ul.tags > li:last-child:after,
#outer #main dl.meta dd ul.commas > li:last-child:after,
#outer #main dl.meta dd.warning > ul > li:last-child:after {
  content: none !important;
  margin: 0 !important;
}

#outer #main .blurb .summary,
#outer #main .blurb blockquote.userstuff {
  background: #FFF0F8 !important;
  border: none !important;
  border-left: 6px solid #FF0090 !important;
  padding: 0.7em 1em !important;
  margin: 0 0 1em !important;
}

#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff p {
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-style: normal !important;
  font-size: 0.85em !important;
  line-height: 1.85 !important;
  color: #101014 !important;
}

#outer #main .blurb dl.stats {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: #101014 !important;
  border: none !important;
  margin: 0 -1.5em !important;
  padding: 0.6em 2.3em !important;
  text-align: left !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline-block !important;
  float: none !important;
  border: none !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  line-height: 1.9 !important;
  white-space: nowrap !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dt {
  color: #8A8A96 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  color: #00E5FF !important;
  font-weight: bold !important;
  margin-right: 1.3em !important;
}

#outer #main .blurb dl.stats dd a {
  color: #B6FF00 !important;
}

#outer #main .blurb p.status,
#outer #main .bookmark p.status,
#outer #main li.bookmark.blurb p.status {
  position: static !important;
  display: block !important;
  order: -5 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: none !important;
  text-indent: 0 !important;
  height: auto !important;
  overflow: visible !important;
  margin: 0 0 0.6em 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main .bookmark p.status span,
#outer #main .bookmark p.status a {
  background: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  font-size: 0 !important;
  margin-right: 0.4em !important;
}

#outer #main .bookmark p.status .private ~ .text,
#outer #main .bookmark p.status .rec ~ .text,
#outer #main .bookmark p.status .private .text,
#outer #main .bookmark p.status .rec .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: #8A8A96 !important;
}

#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #FF0090 !important;
  font-weight: bold !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  background: transparent !important;
  border: none !important;
  border-top: 3px dashed #101014 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.1em 0 0 0 !important;
  padding: 1.1em 0 0 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  color: #101014 !important;
  font-style: italic !important;
}

#outer #main .bookmark .user .heading,
#outer #main .bookmark .user p {
  border: none !important;
  box-shadow: none !important;
}

#outer #main li.blurb ul.actions,
#outer #main li.blurb .actions,
#outer #main li.blurb .navigation.actions,
#outer #main li.blurb > form,
#outer #main li.blurb form.button_to,
#outer #main li.blurb div.button_to,
#outer #main li.blurb > p.actions,
#outer #main li.blurb h4.viewed {
  position: static !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 1.1em 0 0 0 !important;
  padding: 0 !important;
  text-align: right !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main li.blurb ul.actions li,
#outer #main li.blurb .actions li {
  float: none !important;
  display: inline-block !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0.4em 0 0 0.45em !important;
  padding: 0 !important;
  vertical-align: top !important;
}

#outer #main li.blurb .actions a,
#outer #main li.blurb .actions input,
#outer #main li.blurb .actions button,
#outer #main li.blurb .actions .action,
#outer #main li.blurb form.button_to input[type="submit"],
#outer #main li.blurb form.button_to button {
  display: inline-block !important;
  float: none !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb h4.viewed {
  text-align: left !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding-left: 68px !important;
  max-width: 100% !important;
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
  width: 48px !important;
  height: 48px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 3px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: 4px 4px 0 #FF0090 !important;
  overflow: hidden !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.collection.blurb .header p.icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  max-width: 48px !important;
  max-height: 48px !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  max-width: 100% !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module {
  position: relative !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  padding-right: 6.5em !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module .datetime {
  position: absolute !important;
  top: 0.3em !important;
  right: 0.5em !important;
  left: auto !important;
  white-space: nowrap !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  width: auto !important;
  min-height: 64px !important;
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
  border: 3px solid #FFFFFF !important;
  border-radius: 0 !important;
  box-shadow: 5px 5px 0 #FF0090 !important;
  overflow: hidden !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  max-width: 64px !important;
  max-height: 64px !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main ul.commas li:after,
#outer #main dl.meta dd ul.commas li:after {
  content: ", ";
}

#outer #main ul.commas li:last-child:after,
#outer #main dl.meta dd ul.commas li:last-child:after {
  content: none;
}

#outer a.tag {
  background: none !important;
  color: #00E5FF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.8em !important;
  font-weight: bold !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer li:hover > a.tag {
  background: #FF0090 !important;
  color: #FFFFFF !important;
  text-shadow: none !important;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #16161C;
  color: #FFFFFF;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: #FF0090;
  color: #FFFFFF;
}

li.added.tag,
#outer #main form li.added.tag,
#outer #main li.added.tag {
  background: #101014 !important;
  border: 2px solid #FF0090 !important;
  border-radius: 0 !important;
  color: #FFFFFF !important;
}

dl.meta {
  background: #FFFFFF;
  color: #101014;
  border: 3px solid #101014;
  border-radius: 0;
  box-shadow: none;
  padding: 1.4em 1.6em;
}

#outer #main dl.meta {
  display: flow-root !important;
}

#outer #main dl.work.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 1.4em !important;
  width: 100% !important;
  max-width: 44rem !important;
  margin: 1.6em auto 0 !important;
  padding: 1.6rem 2.2rem 1.2rem !important;
  background: #FFFFFF !important;
  border: 3px solid #101014 !important;
  border-bottom: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
}

#outer #main dl.work.meta > dt,
#outer #main dl.meta dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 7em !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 1.4em 0.5em 0 !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  font-weight: bold !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  white-space: normal !important;
  box-sizing: border-box !important;
}

#outer #main dl.work.meta > dd,
#outer #main dl.meta dd {
  grid-column: 2 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 0 0.5em 0 !important;
  color: #101014 !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 0.85em !important;
  text-align: left !important;
  text-indent: 0 !important;
  white-space: normal !important;
  overflow-wrap: break-word !important;
  word-break: normal !important;
  box-sizing: border-box !important;
}

#outer #main dl.work.meta > dd ul,
#outer #main dl.meta dd ul {
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main dl.work.meta > dd ul li,
#outer #main dl.meta dd ul li {
  display: inline !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag,
#outer #main dl.meta .tags a,
#outer #main dl.meta .tags a.tag {
  background: none !important;
  color: #5A2B7A !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  border-bottom: 2px dotted #FF0090 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  background: #B6FF00 !important;
  color: #101014 !important;
}

#outer #main dl.meta dd.relationship,
#outer #main dl.meta dd.relationship a,
#outer #main dl.meta dd.relationship a.tag {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-size: 1.1em !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  color: #FF0090 !important;
  border-bottom: none !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"],
#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #FF0034 !important;
  font-weight: bold !important;
  border-bottom: none !important;
}

#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: #8A8A96 !important;
  font-weight: normal !important;
}

#outer #main dl.meta dd.warning a.tag[href*="Choose"] {
  color: #FF0090 !important;
}

#outer #main dl.meta dl.stats {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta > dd dl.stats dt,
#outer #main dl.work.meta > dd dl.stats dd {
  display: inline-block !important;
  grid-column: auto !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  line-height: 1.9 !important;
  white-space: nowrap !important;
  overflow-wrap: normal !important;
  word-break: normal !important;
  vertical-align: baseline !important;
}

#outer #main dl.meta dl.stats dt {
  color: #8A8A96 !important;
}

#outer #main dl.meta dl.stats dd {
  color: #101014 !important;
  font-weight: bold !important;
  margin-right: 1.2em !important;
}

#workskin {
  width: 100%;
  max-width: 44rem;
  margin: 0 auto 2.5em;
  padding: 1.6rem 2.2rem 3rem;
  font-size: 1.04em;
  background-color: #FFFFFF;
  background-image: radial-gradient(circle 1.5px at 30px 40px, #FFD6EC 0 1.5px, transparent 2.5px),
    radial-gradient(circle 1.5px at 130px 96px, #CFF6FF 0 1.5px, transparent 2.5px),
    radial-gradient(circle 1.5px at 74px 150px, #EAFFB8 0 1.5px, transparent 2.5px);
  background-size: 170px 190px;
  color: #101014;
  border: 3px solid #101014;
  border-top: none;
  border-radius: 0;
  box-shadow: none;
  box-sizing: border-box;
}

.userstuff {
  line-height: 1.85;
  color: #101014;
}

#workskin .userstuff,
#workskin .userstuff p {
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif;
  color: #101014;
}

.userstuff a {
  color: #5A2B7A;
  text-decoration: underline;
}

.userstuff a:hover {
  background: #B6FF00;
  color: #101014;
}

#outer #main #workskin .title,
#outer #main .chapter .title,
#outer #main .preface .title {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  font-size: 1.8em !important;
  line-height: 1.25 !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  text-align: center !important;
  color: #FF0090 !important;
  text-shadow: -1.5px -1.5px 0 #101014, 1.5px -1.5px 0 #101014,
    -1.5px 1.5px 0 #101014, 1.5px 1.5px 0 #101014,
    4px 4px 0 #00E5FF !important;
  background: none !important;
  padding-bottom: 0.15em !important;
  margin: 0 0 0.2em !important;
}

#outer #main #workskin .title a,
#outer #main .chapter .title a,
#outer #main .preface .title a {
  background: none !important;
  color: #FF0090 !important;
  border-bottom-color: #101014 !important;
}

#outer #main #workskin .title:after,
#outer #main .chapter .title:after {
  content: "\2605\5F61 \2716 \2605\5F61" !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  background-image: none !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.4em !important;
  letter-spacing: 0.4em !important;
  color: #C4006F !important;
  text-shadow: none !important;
  margin: 0.7em 0 0 !important;
}

#workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#workskin div.userstuff > p:first-of-type:first-letter {
  float: left;
  margin: 0.06em 0.1em 0 0;
  padding: 0;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif;
  font-size: 4.2em;
  line-height: 0.8;
  font-weight: normal;
  color: #FF0090;
  text-shadow: 3px 3px 0 #00E5FF,
    -1.5px -1.5px 0 #101014, 1.5px -1.5px 0 #101014,
    -1.5px 1.5px 0 #101014, 1.5px 1.5px 0 #101014;
}

#workskin .userstuff[role="article"] blockquote,
.userstuff blockquote {
  background: #FFF0F8;
  border: none;
  border-left: 9px solid #101014;
  box-shadow: inset 14px 0 0 -9px #00E5FF;
  padding: 0.8em 1.2em;
  margin: 1.2em 0;
  color: #101014;
  font-style: italic;
}

.userstuff hr {
  border: 0;
  height: 0;
  margin: 2.4em auto;
  text-align: center;
  overflow: visible;
}

.userstuff hr:after {
  content: "\2605\5F61 \2716 \2605\5F61 \2716 \2605\5F61";
  display: block;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.8em;
  letter-spacing: 0.35em;
  line-height: 0;
  color: #FF0090;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: #101014 !important;
  color: #B6FF00 !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0.2em 0.4em !important;
  font-family: "Courier New", Courier, monospace !important;
}

#workskin .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent !important;
  color: #101014 !important;
  border-color: #101014 !important;
}

#outer #main .notes,
#outer #main div.notes,
#outer #main .notes.module,
#outer #main #notes,
#outer #main .preface .notes,
#outer #main .afterword .notes,
#outer #main .end.notes,
#outer #main .preface .summary,
#outer #main .afterword .summary {
  background: #F0FBFF !important;
  background-image: none !important;
  border: 2px dashed #00E5FF !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: 100% !important;
  max-width: 44rem !important;
  margin: 1.2em auto !important;
  padding: 1em 1.3em !important;
  box-sizing: border-box !important;
  color: #101014 !important;
}

#outer #main .notes .heading,
#outer #main .notes h3,
#outer #main .notes h3.heading,
#outer #main #notes .heading,
#outer #main .preface .summary .heading,
#outer #main .afterword .summary .heading,
#outer #main .preface .module .heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  margin: 0 0 0.5em 0 !important;
  padding: 0 !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}

#outer #main .notes .userstuff,
#outer #main .notes blockquote,
#outer #main .notes blockquote.userstuff,
#outer #main .notes p,
#outer #main .preface .summary .userstuff,
#outer #main .preface .summary p,
#outer #main .afterword .summary .userstuff,
#outer #main .afterword .summary p {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #101014 !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-style: normal !important;
  line-height: 1.85 !important;
}

#outer #main .notes .userstuff,
#outer #main .notes blockquote.userstuff,
#outer #main .notes > p,
#outer #main .preface .summary .userstuff,
#outer #main .preface .summary > p,
#outer #main .afterword .summary .userstuff,
#outer #main .afterword .summary > p {
  font-size: 0.85em !important;
}

#outer #main .notes p + p,
#outer #main .preface .summary p + p {
  margin-top: 0.8em !important;
}

#outer #main .notes a,
#outer #main .notes a:link,
#outer #main .notes a:visited,
#outer #main .preface .summary a {
  color: #5A2B7A !important;
  text-decoration: underline !important;
}

#outer #main .chapter,
#outer #main .chapter .preface,
#outer #main .preface,
#outer #main .preface .module,
#outer #main .afterword,
#outer #main .afterword .module,
#outer #main #workskin .heading,
#outer #main #workskin .module {
  border-color: #101014 !important;
}

#outer #main ul.chapter.actions {
  float: none !important;
  clear: both !important;
  display: flow-root !important;
  width: auto !important;
  text-align: right !important;
  margin: 0 0 2em 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 0 0 0.45em !important;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  background: #16161C !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: 7px 7px 0 rgba(0, 229, 255, 0.55) !important;
}

#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  background: transparent !important;
  border: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  background: transparent !important;
  color: #FFFFFF !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: #FF0090 !important;
  color: #FFFFFF !important;
  text-decoration: none !important;
}

#outer #main .kudos,
#outer #main p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  background: #101014 !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: 100% !important;
  max-width: 44rem !important;
  margin: 0 auto 1.6em !important;
  padding: 1em 1.2em 1.1em !important;
  box-sizing: border-box !important;
  color: #00E5FF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.7em !important;
  line-height: 2.1 !important;
}

#outer #main .kudos p {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .kudos:before,
#outer #main p.kudos:before,
#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "xX_kIdZ_wHo_LeFt_LuV_Xx" !important;
  display: block !important;
  margin-bottom: 0.6em !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-size: 1.7em !important;
  font-weight: normal !important;
  letter-spacing: 0.04em !important;
  text-shadow: 3px 3px 0 #00E5FF !important;
}

#outer #main .kudos a,
#outer #main .kudos a:link,
#outer #main .kudos a:visited {
  background: transparent !important;
  border: none !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  text-decoration: none !important;
}

#outer #main .kudos a:hover,
#outer #main .kudos a:focus {
  background: #B6FF00 !important;
  color: #101014 !important;
  text-decoration: none !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos,
#outer #main dl.statistics .kudos {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  line-height: 1.9 !important;
}

#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before,
#outer #main.stats-index .kudos:before,
#outer #main.stats-index dt.kudos:before,
#outer #main.stats-index dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats dd.kudos a,
#outer #main .stats .kudos a {
  color: #00E5FF !important;
}

#outer #main dl.meta dl.stats dd.kudos a {
  color: #5A2B7A !important;
}

#outer #main ol.comment.index,
#outer #main ul.comment.index,
#outer #main ol.comment,
#outer #main .comment.index,
#outer #main .inbox ol.comment,
#outer #main .inbox .comment.index,
#outer #main fieldset.comments,
#outer #main form.inbox fieldset,
#outer #main .thread,
#outer #main .thread .even,
#outer #main .thread .odd,
#outer #main ul.thread li {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
}

#outer #main li.comment,
#outer #main ol.comment.index li.comment,
#outer #main .index li.comment,
#outer #main .inbox li.comment,
#outer #main li.comment:nth-of-type(odd),
#outer #main li.comment:nth-of-type(even) {
  display: block;
  background: #FFFFFF !important;
  background-image: none !important;
  color: #101014 !important;
  border: 3px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: 6px 6px 0 #00E5FF !important;
  padding: 1.1rem 1.3rem !important;
  margin: 0 0 2.2rem 0 !important;
  overflow: hidden !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  font-size: 1.15em !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  padding: 0 !important;
  margin: 0 0 0.7rem 0 !important;
}

#outer #main li.comment .byline a {
  color: #FF0090 !important;
}

#outer #main li.comment .byline a:hover {
  color: #00E5FF !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  margin-top: 0.3rem !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  width: 58px !important;
  height: 58px !important;
  margin: 0 1rem 0.5rem 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 3px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: 5px 5px 0 #FF0090 !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 58px !important;
  height: 58px !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff {
  font-size: 0.87em !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #101014 !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-style: normal !important;
  line-height: 1.85 !important;
}

#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  text-align: right !important;
  margin: 1rem 0 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment > ul.actions li {
  display: inline-block !important;
  margin: 0.4em 0 0 0.45em !important;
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
  background: transparent !important;
  border: 3px solid #8A8A96 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.5em 1.1em !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied {
  border-color: #FF0090 !important;
  color: #FF0090 !important;
}

#outer #main .comment .actions label,
#outer #main li.comment .actions label {
  display: inline-block !important;
  line-height: 1.25 !important;
  cursor: pointer !important;
}

#outer #main li.comment .actions label input[type="checkbox"],
#outer #main .comment .actions label input[type="checkbox"],
#outer #main .inbox label input[type="checkbox"] {
  margin: 0 0.6em 0 0 !important;
  vertical-align: -3px !important;
}

#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main #inbox-filters label {
  color: #FFFFFF !important;
  cursor: pointer !important;
}

#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .odd,
#outer #main .even,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main .comment.form,
#outer #main .inbox .comment {
  background: #16161C !important;
  background-image: none !important;
  border-color: #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #FFFFFF !important;
}

#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  background: #0B0B0F !important;
  color: #FFFFFF !important;
  border: 2px solid #00E5FF !important;
  border-radius: 0 !important;
}

#outer #main .feedback .actions {
  text-align: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
#outer #main .actions label,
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
#outer #main .navigation select,
#outer #main .pagination a,
#outer #main .pagination button,
#outer #main .button {
  appearance: none !important;
  display: inline-block !important;
  vertical-align: middle !important;
  background: #101014 !important;
  background-image: none !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #00E5FF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  line-height: 1.25 !important;
  height: auto !important;
  min-height: 0 !important;
  padding: 0.6em 1.2em !important;
  box-sizing: border-box !important;
  transition: background-color 0.15s ease, color 0.15s ease, border-color 0.15s ease !important;
}

#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .actions button:hover,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main button:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="submit"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .pagination button:hover {
  background: #FF0090 !important;
  border-color: #FF0090 !important;
  color: #FFFFFF !important;
  text-decoration: none !important;
}

#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .navigation .current a {
  background: #B6FF00 !important;
  background-image: none !important;
  border: 3px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #101014 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.6em 1.2em !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #101014 !important;
  line-height: 1.25 !important;
  padding: 0 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
  border-color: #8A8A96 !important;
  color: #8A8A96 !important;
}

#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover {
  background: #101014 !important;
  border-color: #8A8A96 !important;
  color: #8A8A96 !important;
}

#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main .action.hidden,
#outer #main li.hidden:not(.narrow-shown),
#outer .actions a.hidden,
#outer a.hidden {
  display: none !important;
}

.pagination {
  text-align: center;
}

#outer #main .pagination li {
  display: inline-block !important;
  margin: 0.3em 0.15em !important;
}

#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  display: inline-block !important;
  background: #B6FF00 !important;
  background-image: none !important;
  border: 3px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #101014 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  padding: 0.6em 1.2em !important;
}

input,
textarea,
select {
  background: #16161C;
  color: #FFFFFF;
  border: 2px solid #00E5FF;
  border-radius: 0;
  box-shadow: none;
}

input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background: #16161C !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border-color: #FF0090 !important;
  box-shadow: none !important;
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
  border-color: #FF0090 !important;
  box-shadow: none !important;
  color: #FFFFFF !important;
}

#outer #main form dt,
#outer #main form dt label,
#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main form .required,
#outer #main .post dt {
  color: #00E5FF !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main fieldset label,
#outer #main form label {
  color: #FFFFFF !important;
  cursor: pointer !important;
}

#outer #main form .heading,
#outer #main form h3,
#outer #main form h4,
#outer #main .post .heading {
  background: transparent !important;
  background-image: none !important;
  border-color: #FF0090 !important;
  box-shadow: none !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  text-transform: uppercase !important;
}

#outer #main fieldset legend {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  font-size: 1.3em !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
}

#outer #main fieldset legend:before {
  content: "\2605 ";
  font-size: 0.7em;
  vertical-align: 0.15em;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  font-size: 0.42em !important;
  margin-left: 0.8em !important;
  vertical-align: middle !important;
}

#outer #main form input[type="text"],
#outer #main form input[type="password"],
#outer #main form input[type="email"],
#outer #main form input[type="url"],
#outer #main form input[type="search"],
#outer #main form input[type="number"],
#outer #main form input[type="date"],
#outer #main form textarea,
#outer #main form select {
  background: #16161C !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border: 2px solid #00E5FF !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main select option {
  background: #16161C;
  color: #FFFFFF;
}

#outer #main .indicator,
#outer #main .filters .indicator,
#outer #main #work-filters .indicator,
#outer #main #bookmark-filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"],
#outer #main .actions input[type="checkbox"],
#outer #main .actions input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main .filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main li.comment input[type="checkbox"],
#outer #main .comment .actions input[type="checkbox"],
#outer #main .inbox input[type="checkbox"],
#outer #main .inbox input[type="radio"] {
  appearance: none !important;
  position: relative !important;
  top: auto !important;
  left: auto !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 17px !important;
  height: 17px !important;
  min-width: 17px !important;
  min-height: 17px !important;
  max-width: 17px !important;
  max-height: 17px !important;
  margin: 0 0.55em 0 0 !important;
  padding: 0 !important;
  background-color: #FFFFFF !important;
  background-image: none !important;
  background-repeat: no-repeat !important;
  border: 2px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  line-height: 1 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transition: background-color 0.12s ease, border-color 0.12s ease !important;
}

#outer #main input[type="checkbox"]:hover,
#outer #main input[type="radio"]:hover,
#outer #main .actions input[type="checkbox"]:hover,
#outer #main .actions input[type="radio"]:hover,
#outer #main .filters input[type="checkbox"]:hover,
#outer #main li.comment input[type="checkbox"]:hover,
#outer #main .inbox input[type="checkbox"]:hover {
  background-color: #FFFFFF !important;
  border-color: #FF0090 !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main .actions input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  border-color: #FF0090 !important;
  outline: none !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="checkbox"]:checked:hover,
#outer #main .actions input[type="checkbox"]:checked,
#outer #main .actions input[type="checkbox"]:checked:hover,
#outer #main .filters input[type="checkbox"]:checked,
#outer #main #inbox-filters input[type="checkbox"]:checked,
#outer #main li.comment input[type="checkbox"]:checked,
#outer #main li.comment input[type="checkbox"]:checked:hover,
#outer #main .comment .actions input[type="checkbox"]:checked,
#outer #main .inbox input[type="checkbox"]:checked,
#outer #main .inbox input[type="checkbox"]:checked:hover {
  background-color: #FF0090 !important;
  background-image: linear-gradient(135deg, transparent 0 40%, #FFFFFF 40% 60%, transparent 60% 100%),
    linear-gradient(45deg, transparent 0 33%, #FFFFFF 33% 67%, transparent 67% 100%) !important;
  background-size: 7px 7px, 4px 4px !important;
  background-position: 4.5px 2.5px, 1px 5.5px !important;
  border-color: #101014 !important;
}

#outer #main input[type="radio"]:checked,
#outer #main .actions input[type="radio"]:checked,
#outer #main .filters input[type="radio"]:checked,
#outer #main #inbox-filters input[type="radio"]:checked,
#outer #main .inbox input[type="radio"]:checked {
  background-color: #FF0090 !important;
  background-image: none !important;
  border-color: #101014 !important;
  box-shadow: inset 0 0 0 2px #FFFFFF !important;
}

#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked,
#outer #main .exclude input[type="checkbox"]:checked:hover {
  background-color: #FF0034 !important;
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main input[type="hidden"] {
  display: none !important;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  background: #16161C !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border: 2px solid #00E5FF !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.5em 0.7em !important;
  max-width: 100% !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 0.85em !important;
  cursor: pointer !important;
}

#outer input[type="file"]::file-selector-button {
  appearance: none;
  background: #101014;
  background-image: none;
  border: 3px solid #FF0090;
  border-radius: 0;
  box-shadow: none;
  color: #00E5FF;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.7em;
  font-weight: bold;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  padding: 0.6em 1.2em;
  margin: 0 1.2em 0 0;
  cursor: pointer;
}

#outer input[type="file"]::file-selector-button:hover {
  background: #FF0090;
  color: #FFFFFF;
}

#outer input[type="file"]::-webkit-file-upload-button {
  appearance: none;
  background: #101014;
  background-image: none;
  border: 3px solid #FF0090;
  border-radius: 0;
  box-shadow: none;
  color: #00E5FF;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.7em;
  font-weight: bold;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  padding: 0.6em 1.2em;
  margin: 0 1.2em 0 0;
  cursor: pointer;
}

#outer input[type="file"]::-webkit-file-upload-button:hover {
  background: #FF0090;
  color: #FFFFFF;
}

#outer #main form dd.icon,
#outer #main form p.icon {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main form dd.icon img,
#outer #main form p.icon img {
  border: 3px solid #FFFFFF !important;
  border-radius: 0 !important;
  box-shadow: 5px 5px 0 #FF0090 !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message {
  display: none !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0.5em 0 0 0 !important;
  padding: 0.5em 1em !important;
  background: #FF0034 !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  font-style: normal !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  line-height: 1.7 !important;
  text-align: left !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
  box-sizing: border-box !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after,
#outer .LV_validation_message.LV_invalid:before,
#outer .LV_validation_message.LV_invalid:after {
  display: none !important;
  content: none !important;
}

#outer .LV_validation_message:empty,
#outer .LV_valid,
#outer .LV_validation_message.LV_valid {
  display: none !important;
}

#outer .LV_invalid_field,
#outer input.LV_invalid_field,
#outer textarea.LV_invalid_field,
#outer #main .LV_invalid_field {
  border-color: #FF0034 !important;
  box-shadow: none !important;
}

#outer #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  overflow: visible !important;
  max-width: 84em !important;
}

#outer #main.filtered > * {
  flex: 0 0 100%;
  max-width: 100%;
  min-width: 0;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index,
#outer #main.filtered > ol.work.index,
#outer #main.filtered > ul.work.index,
#outer #main.filtered > ol.bookmark.index {
  flex: 6 1 30em !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  order: 2 !important;
  float: none !important;
  padding-right: 2em !important;
}

#outer #main.filtered > .filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters,
#outer #main.filtered > form.filters {
  flex: 1 1 15em !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  order: 3 !important;
  float: none !important;
}

#outer #main.filtered > .pagination {
  order: 4 !important;
}

#outer #main.filtered > .pagination:first-of-type {
  order: 0 !important;
}

#outer #main.filtered,
#outer #main .flash,
#outer #main form.filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main .filters fieldset,
#outer #main .filters fieldset fieldset,
#outer #main .filters legend,
#outer #main .filters div,
#outer #main .filters p,
#outer #main .filters dl,
#outer #main .filters dl.filters,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters dd.expandable,
#outer #main .filters ul,
#outer #main .filters ol,
#outer #main .filters ul.expandable,
#outer #main .filters ul.expandable.secondary,
#outer #main .filters li,
#outer #main .filters label,
#outer #main .filters .heading,
#outer #main .filters .landmark,
#outer #main .filters .expander,
#outer #main .filters .expandable,
#outer #main .filters .actions,
#outer #main .filters .submit,
#outer #main .filters .group,
#outer #main .filters .module,
#outer #main #work-filters fieldset,
#outer #main #work-filters div,
#outer #main #work-filters p,
#outer #main #work-filters dl,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters ul,
#outer #main #work-filters li,
#outer #main #bookmark-filters fieldset,
#outer #main #bookmark-filters div,
#outer #main #bookmark-filters dl,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters li {
  background: transparent !important;
  background-color: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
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
.filters ul.actions,
#outer #main .filters ul.expandable,
#outer #main .filters ul.expandable.secondary,
#outer #main #work-filters ul.expandable.secondary,
#outer #main #bookmark-filters ul.expandable.secondary {
  border: none !important;
  box-shadow: none !important;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters {
  background: #0B0B0F !important;
  background-image: none !important;
  border: 3px solid #FF0090 !important;
  padding: 1.2em !important;
  box-sizing: border-box !important;
}

#outer #main .filters fieldset,
#outer #main .filters dl,
#outer #main .filters dl.filters,
#outer #main form.filters fieldset,
#outer #main form.filters dl,
#outer #main #work-filters fieldset,
#outer #main #work-filters dl,
#outer #main #bookmark-filters fieldset,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters fieldset,
#outer #main #inbox-filters dl {
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  box-sizing: border-box !important;
}

#outer #main .filters dt,
#outer #main .filters dd,
#outer #main form.filters dt,
#outer #main form.filters dd {
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin-left: 0 !important;
  box-sizing: border-box !important;
}

#outer #main #work-filters,
#outer #main #work-filters *,
#outer #main #bookmark-filters,
#outer #main #bookmark-filters *,
#outer #main.filtered .filters,
#outer #main.filtered .filters * {
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
}

#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main.filtered .filters {
  font-size: 0.92em !important;
}

#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  color: #FF0090 !important;
}

#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #00E5FF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

.filters,
.filters .expander,
.filters .heading,
.filters legend,
.filters label {
  color: #FFFFFF !important;
}

#outer #main .filters p.filtered.actions,
#outer #main .filters dd.submit.actions {
  text-align: center !important;
  margin-left: 0 !important;
  width: auto !important;
}

#outer #main .narrow-shown,
#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  text-align: center !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown,
#outer #main .narrow-shown.hidden,
#outer #main p.narrow-shown.hidden.actions,
#outer #main .narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#leave_filters {
  visibility: visible !important;
  clip: auto !important;
  overflow: visible !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  opacity: 1 !important;
  text-indent: 0 !important;
}

#outer #main .narrow-shown a,
#outer #main .narrow-shown > a,
#outer #main p.narrow-shown a,
#outer #main .narrow-shown a.action,
#outer #main .narrow-shown a#go_to_filters,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  display: inline-block !important;
  margin: 0.6em auto !important;
}

#outer #main form.filters:before,
#outer #main form.filters:after,
#outer #main #work-filters:before,
#outer #main #work-filters:after,
#outer #main #bookmark-filters:before,
#outer #main #bookmark-filters:after,
#outer #main #inbox-filters:before,
#outer #main #inbox-filters:after,
#outer #main.filtered:before,
#outer #main.filtered:after,
body:before,
body:after,
html:before,
html:after {
  content: none !important;
  display: none !important;
  background: transparent !important;
}

th,
thead td {
  background: #101014;
  color: #B6FF00;
  border: none;
  border-bottom: 3px solid #FF0090;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  font-size: 0.64em;
  font-weight: bold;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

td {
  background: transparent;
  border-bottom: 1px solid rgba(255, 0, 144, 0.3);
  color: #FFFFFF;
}

.listbox {
  background: transparent;
  border: none;
  border-radius: 0;
  box-shadow: none;
}

#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main .listbox {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .listbox .heading,
#outer #main .listbox > .heading,
#outer #main .listbox h3.heading,
#outer #main .listbox h4.heading,
#outer #main .listbox h3,
#outer #main ul.media .heading,
#outer #main ul.media li > .heading,
#outer #main .fandom.listbox .heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 3px dashed #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  text-transform: uppercase !important;
}

#outer #main .listbox .heading a,
#outer #main .listbox > .heading a,
#outer #main .listbox h3.heading a,
#outer #main ul.media .heading a {
  background: transparent !important;
  color: #FF0090 !important;
  text-decoration: none !important;
}

.listbox .index {
  background: transparent;
  box-shadow: none;
}

#outer #main .listbox .index li:not(.blurb),
#outer #main .listbox .index li:nth-child(odd):not(.blurb),
#outer #main .listbox .index li:nth-child(even):not(.blurb),
#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb) {
  background: transparent !important;
}

h4.viewed {
  background: transparent;
  color: #8A8A96;
}

#outer .notice,
#outer #main .notice,
#outer #main p.notice,
#outer #main ul.notice,
#outer #main div.notice,
#outer #main dd.notice,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .flash.notice,
#outer #main .footnote,
#outer #main .comment_form ~ .footnote {
  background: #16161C !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border: none !important;
  border-left: 8px solid #00E5FF !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
}

#outer #main .notice li,
#outer #main .notice p,
#outer #main .footnote li,
#outer #main .footnote p {
  background: transparent !important;
  color: #FFFFFF !important;
}

#outer #main .notice a,
#outer #main .footnote a {
  color: #B6FF00 !important;
}

#outer .caution,
#outer #main .caution,
#outer #main .flash.caution {
  background: #16161C !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border: none !important;
  border-left: 8px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer .error,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .flash.error,
#outer #main .flash.alert {
  background: #16161C !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border: none !important;
  border-left: 8px solid #FF0034 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  font-weight: bold !important;
}

#outer #main p.muted.notice {
  display: none !important;
}

#modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content {
  background: #16161C !important;
  color: #FFFFFF !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: 10px 10px 0 rgba(0, 229, 255, 0.6) !important;
}

#outer #tos_prompt a {
  color: #B6FF00 !important;
  text-decoration: underline !important;
}

#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}

#outer #main [style*="display: none"],
#outer #main [style*="display:none"] {
  display: none !important;
}

#stat_chart,
#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions {
  display: none !important;
}

#outer #main.stats-index > h3.heading:not(.landmark) {
  display: block !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.68em !important;
  font-weight: bold !important;
  letter-spacing: 0.26em !important;
  text-transform: uppercase !important;
  margin: 2.6rem 0 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index > h3.heading:not(.landmark):before {
  content: "\2605\00a0";
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 2rem 0 0 0 !important;
  padding: 1.2rem 2rem 1.4rem !important;
  background: #FFFFFF !important;
  border: 3px solid #101014 !important;
  border-radius: 0 !important;
  box-shadow: 7px 7px 0 #FF0090 !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  overflow: visible !important;
  width: auto !important;
  margin: 0 !important;
  padding: 16px 2em 16px 0 !important;
  border: none !important;
  border-bottom: 2px dashed #101014 !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.2em !important;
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
  overflow: visible !important;
  width: auto !important;
  margin: 0 !important;
  padding: 16px 0 !important;
  border: none !important;
  border-bottom: 2px dashed #101014 !important;
  text-align: right !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-size: 1.9em !important;
  line-height: 1 !important;
  text-shadow: 2px 2px 0 #00E5FF !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main.stats-index ul.statistics.index {
  display: block !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  box-sizing: border-box !important;
}

#outer #main.stats-index ul.statistics.index > li,
#outer #main.stats-index li.fandom.listbox {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 3rem 0 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  box-sizing: border-box !important;
}

#outer #main.stats-index li.fandom.listbox > h5.heading,
#outer #main.stats-index ul.statistics.index > li > h5,
#outer #main.stats-index ul.statistics.index > li > h4,
#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: none !important;
  box-shadow: none !important;
  text-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  font-size: 1.5em !important;
  line-height: 1.2 !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index li.fandom.listbox > h5.heading:after,
#outer #main.stats-index ul.statistics.index > li > h5:after,
#outer #main.stats-index .index h4:after,
#outer #main.stats-index .index h5:after {
  content: "\0000A0" !important;
  display: block !important;
  font-size: 0 !important;
  line-height: 0 !important;
  width: 100% !important;
  height: 14px !important;
  margin: 12px 0 0 !important;
  background-color: #FF0090 !important;
  background-image: linear-gradient(45deg, #0B0B0F 25%, transparent 25% 75%, #0B0B0F 75%),
    linear-gradient(45deg, #0B0B0F 25%, transparent 25% 75%, #0B0B0F 75%) !important;
  background-size: 14px 14px !important;
  background-position: 0 0, 7px 7px !important;
}

#outer #main.stats-index li.fandom.listbox > h5.heading a {
  color: #FF0090 !important;
}

#outer #main.stats-index li.fandom ul.index,
#outer #main.stats-index ul.statistics.index ul.index {
  display: block !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  box-sizing: border-box !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li,
#outer #main.stats-index li.fandom ul.index > li {
  display: block !important;
  float: none !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 2px solid rgba(255, 0, 144, 0.35) !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0.7rem 0.4rem 0.65rem !important;
  box-sizing: border-box !important;
  text-align: left !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 1em !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  line-height: 1.6 !important;
  transition: background-color 0.15s ease !important;
}

#outer #main.stats-index li.fandom ul.index > li:hover {
  background: rgba(255, 0, 144, 0.1) !important;
}

#outer #main.stats-index li.fandom ul.index > li:last-child {
  border-bottom: 2px solid rgba(255, 0, 144, 0.35) !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl,
#outer #main.stats-index ul.statistics.index ul.index > li > dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dt,
#outer #main.stats-index ul.statistics.index ul.index > li > dl > dt {
  flex: 1 1 17em !important;
  min-width: 0 !important;
  width: auto !important;
  float: none !important;
  clear: none !important;
  margin: 0 !important;
  padding: 0 1.6em 0 0 !important;
  box-sizing: border-box !important;
  border: none !important;
  text-align: left !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  line-height: 1.7 !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dd,
#outer #main.stats-index ul.statistics.index ul.index > li > dl > dd {
  flex: 0 1 auto !important;
  width: auto !important;
  float: none !important;
  clear: none !important;
  margin: 0 0 0 auto !important;
  padding: 0 !important;
  border: none !important;
  text-align: right !important;
}

#outer #main.stats-index li.fandom ul.index > li dt a,
#outer #main.stats-index .index li a {
  color: #00E5FF !important;
  font-weight: bold !important;
  text-decoration: none !important;
  border-bottom: 2px solid rgba(0, 229, 255, 0.45) !important;
}

#outer #main.stats-index .index li a:hover {
  background: #FF0090 !important;
  color: #FFFFFF !important;
  border-bottom-color: #FF0090 !important;
}

#outer #main.stats-index li.fandom ul.index > li dt span.words,
#outer #main.stats-index li.fandom ul.index > li dt .words {
  display: inline-block !important;
  margin-left: 0.7em !important;
  color: #8A8A96 !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  white-space: nowrap !important;
}

#outer #main.stats-index li.fandom ul.index > li dt span.fandom {
  display: inline-block !important;
  margin-left: 0.7em !important;
  color: #B6FF00 !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: none !important;
  display: inline-block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  padding-left: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index dl.stats dd {
  float: none !important;
  display: inline-block !important;
  width: auto !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  line-height: 1.9 !important;
  white-space: nowrap !important;
  vertical-align: baseline !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  color: #8A8A96 !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd a,
#outer #main.stats-index .index dl.stats dd {
  color: #00E5FF !important;
  font-weight: bold !important;
  margin-right: 1.2em !important;
}

#outer #main.stats-index dl.stats dd:last-of-type,
#outer #main.stats-index .index dl.stats dd:last-of-type {
  margin-right: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  width: 100% !important;
  margin: 2rem 0 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border-top: 3px solid #FF0090 !important;
  box-sizing: border-box !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1em 1.5em 1em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.3) !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 0.86em !important;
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
  padding: 1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.3) !important;
}

#outer #main.subscriptions-index dl.subscription.index dd,
#outer #main.subscriptions-index dl.subscription.index dd form,
#outer #main.subscriptions-index dl.subscription.index dd fieldset,
#outer #main.subscriptions-index dl.subscription.index dd dl,
#outer #main.subscriptions-index dl.subscription.index dd dt,
#outer #main.subscriptions-index dl.subscription.index dd dd,
#outer #main.subscriptions-index dl.subscription.index dd div,
#outer #main.subscriptions-index dl.subscription.index dd p,
#outer #main.subscriptions-index dl.subscription.index dd span,
#outer #main.subscriptions-index dl.subscription.index dd ul,
#outer #main.subscriptions-index dl.subscription.index dd li,
#outer #main.subscriptions-index form,
#outer #main.subscriptions-index fieldset,
#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #FFFFFF !important;
  border: none !important;
  text-decoration: none !important;
  font-size: 1.1em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a:hover {
  color: #B6FF00 !important;
  text-decoration: underline !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #8A8A96 !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.54em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate h2.heading {
  display: block !important;
  margin: 0.8em 0 0 !important;
  padding-bottom: 0.5em !important;
  border-bottom: 3px solid #FF0090 !important;
}

#outer #main.works-navigate h2.heading:after {
  content: none !important;
}

#outer #main.works-navigate h2.heading a {
  color: #FF0090 !important;
  text-decoration: none !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.3) !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #FFFFFF !important;
  text-decoration: none !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 0.94em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #B6FF00 !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.6em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main.docs.index:not(.support) .news,
#outer #main ul.news,
#outer #main .admin-banner,
#outer #main .social,
#outer #main .follow,
#outer #main.home .social,
#outer #main.docs.index:not(.support) .social,
#outer #main.home .follow,
#outer #main.docs.index:not(.support) .follow {
  display: none !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}

#outer #main .splash > .favorite {
  order: 1 !important;
  float: none !important;
  width: 48% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .latest.messages {
  order: 2 !important;
  float: none !important;
  width: 48% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .random.readings {
  order: 3 !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  margin: 0 !important;
}

#outer #main .splash .module,
#outer #main .splash .favorite,
#outer #main .splash .favorite .heading,
#outer #main .splash .favorite ul,
#outer #main .splash .favorite ol,
#outer #main .splash .favorite li,
#outer #main .splash .favorite li a,
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash .favorite li:nth-of-type(even) a,
#outer #main.home .favorite,
#outer #main.docs.index:not(.support) .favorite,
#outer #main.home .favorite ul,
#outer #main.docs.index:not(.support) .favorite ul,
#outer #main.home .favorite li,
#outer #main.docs.index:not(.support) .favorite li,
#outer #main.home .favorite li a,
#outer #main.docs.index:not(.support) .favorite li a {
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main.home .favorite li a:hover,
#outer #main.docs.index:not(.support) .favorite li a:hover {
  background: #FF0090 !important;
  color: #FFFFFF !important;
  text-decoration: none !important;
  text-shadow: none !important;
}

#outer #main .splash .heading,
#outer #main .splash h3.heading,
#outer #main .splash h4.heading,
#outer #main .splash .title,
#outer #main .splash span.title,
#outer #main.home .heading,
#outer #main.docs.index:not(.support) .heading,
#outer #main.home h3.heading,
#outer #main.docs.index:not(.support) h3.heading,
#outer #main.home h4.heading,
#outer #main.docs.index:not(.support) h4.heading,
#outer #main.home .title,
#outer #main.docs.index:not(.support) .title {
  background: transparent !important;
  border-top: none !important;
  border-bottom: none !important;
  color: #FF0090 !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-weight: normal !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
}

#outer #main.home .browse p,
#outer #main.docs.index:not(.support) .browse p {
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, "DejaVu Sans", sans-serif !important;
  font-size: 0.88em !important;
  line-height: 1.9 !important;
  max-width: 40em !important;
  margin: 0 0 2.2em 0 !important;
}

#outer #main.home .browse ul,
#outer #main.docs.index:not(.support) .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border-top: 3px solid #FF0090 !important;
}

#outer #main.home .browse li,
#outer #main.docs.index:not(.support) .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.3) !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
}

#outer #main.home .browse li a,
#outer #main.docs.index:not(.support) .browse li a,
#outer #main .browse .index a {
  display: block !important;
  position: relative !important;
  background: none !important;
  color: #FFFFFF !important;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif !important;
  font-size: 22px !important;
  font-weight: normal !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  line-height: 1.25 !important;
  padding: 0.9em 0 0.9em 2em !important;
}

#outer #main.home .browse li a:before,
#outer #main.docs.index:not(.support) .browse li a:before {
  content: "\2605";
  position: absolute !important;
  left: 0 !important;
  top: 0.9em !important;
  color: #FF0090 !important;
  font-size: 0.7em !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:hover,
#outer #main.docs.index:not(.support) .browse li a:hover,
#outer #main.home .browse li a:focus,
#outer #main.docs.index:not(.support) .browse li a:focus {
  background: none !important;
  color: #FF0090 !important;
  text-decoration: none !important;
}

#outer #main.home .browse li a:hover:before,
#outer #main.docs.index:not(.support) .browse li a:hover:before {
  color: #B6FF00 !important;
}

#footer,
#outer #footer,
#footer.region {
  position: relative !important;
  background-color: #0B0B0F !important;
  background-image: none !important;
  border-top: 4px solid #FF0090 !important;
  display: flow-root !important;
  clear: both !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 2.2em 2.5em 2.6em !important;
  box-sizing: border-box !important;
  overflow-wrap: break-word !important;
  text-align: center !important;
  color: #8A8A96 !important;
}

#footer *,
#outer #footer * {
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow-wrap: break-word !important;
}

#footer .landmark,
#outer #footer .landmark {
  max-width: 1px !important;
}

#footer:after {
  content: "\0000A0";
  display: block;
  clear: both;
  height: 0;
  font-size: 0;
  line-height: 0;
  visibility: hidden;
}

#footer:before {
  content: "sTiLl OnLiNe SiNcE 2oo7";
  display: block;
  clear: both;
  width: auto;
  text-align: center;
  margin: 0 0 1.6em;
  color: #B6FF00;
  font-family: Impact, Haettenschweiler, "Arial Narrow Bold", "Arial Black", Charcoal, sans-serif;
  font-size: 1.5em;
  letter-spacing: 0.05em;
  text-shadow: 3px 3px 0 #FF0090;
}

#footer .landmark,
#footer h3.landmark,
#footer h3.landmark.heading,
#footer .landmark.heading {
  position: absolute !important;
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

#footer .landmark:before,
#footer .landmark.heading:before {
  content: none !important;
}

#footer ul.navigation,
#footer ul.navigation.actions,
#footer > ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: center !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 72em !important;
  margin: 0 auto !important;
  padding: 0 !important;
  list-style: none !important;
  text-align: left !important;
  box-sizing: border-box !important;
}

#footer .module,
#footer ul.navigation > li,
#footer ul.navigation > li.module,
#footer > ul > li {
  display: block !important;
  flex: 1 1 11em !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 34em !important;
  margin: 0 !important;
  padding: 0 2.2em 1.8em 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  text-align: left !important;
  box-sizing: border-box !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  display: block !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  margin: 0 0 0.9em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border-bottom: 2px solid rgba(255, 0, 144, 0.45) !important;
}

#footer .heading:before {
  content: "\2605\00a0";
}

#footer ul.menu,
#footer li.module ul.menu {
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#footer ul.menu > li,
#footer li.module ul.menu > li,
#footer li li {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0.3em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.16) !important;
  text-align: left !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  line-height: 1.9 !important;
}

#footer ul.menu > li:last-child,
#footer li.module ul.menu > li:last-child {
  border-bottom: none !important;
}

#footer a,
#footer a:link,
#footer a:visited {
  background: transparent !important;
  border: none !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  line-height: 1.9 !important;
}

#footer ul.menu a,
#footer ul.menu a:link,
#footer ul.menu a:visited {
  display: inline !important;
  font-size: 1em !important;
  letter-spacing: inherit !important;
  line-height: inherit !important;
  transition: color 0.15s ease !important;
}

#footer a:hover,
#footer a:focus {
  background: transparent !important;
  color: #00E5FF !important;
  text-decoration: underline !important;
}

#footer .menu li form.button_to,
#footer ul li form.button_to,
#footer li form.button_to {
  display: inline !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#footer .menu li button,
#footer ul li form.button_to button,
#footer li button,
#footer li input[type="submit"] {
  appearance: none !important;
  display: inline !important;
  width: auto !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  line-height: 1.9 !important;
  margin: 0 !important;
  padding: 0 !important;
  cursor: pointer !important;
  transition: color 0.15s ease !important;
}

#footer .menu li button:hover,
#footer ul li form.button_to button:hover,
#footer li button:hover,
#footer li input[type="submit"]:hover {
  background: none !important;
  box-shadow: none !important;
  color: #00E5FF !important;
  text-decoration: none !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #16161C !important;
  background-image: none !important;
  border-color: #FF0090 !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  background: transparent !important;
  border: none !important;
  color: #FFFFFF !important;
}

#outer .mce-ico {
  filter: brightness(0%) invert(90%) !important;
}

#outer #main .skins .icon,
#outer #main .skins p.icon,
#outer #main li.skin .icon,
#outer #main li.skin p.icon,
#outer #main .skin .icon img,
#outer #main .skins .icon img {
  display: none !important;
}

#outer .symbol.question,
#outer .symbol.question a,
#outer span.question {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer .symbol.question a img,
#outer span.question img,
img[src*="lockblue"] {
  filter: brightness(0%) invert(85%) !important;
}

#outer #main .module,
#outer #main .primary.header.module {
  float: none !important;
  width: auto !important;
}

#outer #main.pseuds-show,
#outer #main.profile-show,
#outer #main.users-show,
#outer #main.works-index.dashboard,
#outer #main.bookmarks-index.dashboard,
#outer #main.series-index.dashboard,
#outer #main.collections-index.dashboard,
#outer #main.readings-index.dashboard,
#outer #main.works-search,
#outer #main.bookmarks-search,
#outer #main.people-search,
#outer #main.tags-search {
  background-color: #0B0B0F !important;
  border: 3px solid #FF0090 !important;
  box-sizing: border-box !important;
}

#outer #main.pseuds-show,
#outer #main.profile-show,
#outer #main.works-search,
#outer #main.bookmarks-search,
#outer #main.people-search,
#outer #main.tags-search {
  max-width: 66em !important;
}

#outer #main.users-show,
#outer #main.works-index.dashboard,
#outer #main.bookmarks-index.dashboard,
#outer #main.series-index.dashboard,
#outer #main.collections-index.dashboard,
#outer #main.readings-index.dashboard {
  max-width: 76em !important;
}

#outer #main.pseuds-show:before,
#outer #main.profile-show:before,
#outer #main.users-show:before,
#outer #main.works-index.dashboard:before,
#outer #main.bookmarks-index.dashboard:before,
#outer #main.series-index.dashboard:before,
#outer #main.collections-index.dashboard:before,
#outer #main.readings-index.dashboard:before,
#outer #main.works-search:before,
#outer #main.bookmarks-search:before,
#outer #main.people-search:before,
#outer #main.tags-search:before {
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  z-index: -1 !important;
  display: block !important;
  overflow: hidden !important;
  background-color: #0B0B0F !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  text-align: center !important;
  word-break: break-all !important;
}

#outer #main.pseuds-show:before,
#outer #main.profile-show:before,
#outer #main.works-index.dashboard:before,
#outer #main.bookmarks-index.dashboard:before,
#outer #main.series-index.dashboard:before,
#outer #main.collections-index.dashboard:before,
#outer #main.readings-index.dashboard:before {
  content: "\0000A0" !important;
  font-size: 0 !important;
  line-height: 0 !important;
  background-image: repeating-linear-gradient(45deg, rgba(255, 0, 144, 0.85) 0 34px, transparent 34px 68px),
    repeating-linear-gradient(-45deg, rgba(255, 0, 144, 0.85) 0 34px, transparent 34px 68px),
    repeating-linear-gradient(45deg, #B6FF00 0 3px, transparent 3px 96px),
    repeating-linear-gradient(-45deg, #B6FF00 0 3px, transparent 3px 96px) !important;
}

#outer #main.works-search:before,
#outer #main.bookmarks-search:before,
#outer #main.people-search:before,
#outer #main.tags-search:before {
  content: "\2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605 \2605" !important;
  color: #FF0090 !important;
  opacity: 0.5 !important;
  font-size: 40px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.55em !important;
}

#outer #main.profile-show .primary.header.module,
#outer #main.pseuds-show .primary.header.module {
  min-height: 76px !important;
  margin: 0 0 1.6em !important;
  padding: 0 0 0 88px !important;
}

#outer #main.profile-show h2.heading,
#outer #main.pseuds-show h2.heading {
  text-align: left !important;
  margin: 0 0 0.4em !important;
}

#outer #main.profile-show h2.heading:after,
#outer #main.pseuds-show h2.heading:after {
  display: none !important;
}

#outer #main.profile-show dl.meta,
#outer #main.pseuds-show dl.meta {
  display: flow-root !important;
  margin: 0 0 1.8em !important;
  padding: 1.3rem 1.6rem !important;
  box-shadow: 9px 9px 0 #00E5FF !important;
}

#outer #main.profile-show dl.meta dt,
#outer #main.pseuds-show dl.meta dt {
  float: left !important;
  clear: left !important;
  width: 11em !important;
  margin: 0 !important;
  padding: 0 1em 0.7em 0 !important;
  box-sizing: border-box !important;
}

#outer #main.profile-show dl.meta dd,
#outer #main.pseuds-show dl.meta dd {
  float: none !important;
  width: auto !important;
  margin: 0 0 0 11em !important;
  padding: 0 0 0.7em 0 !important;
}

#outer #main .bio.module {
  background: transparent !important;
  border: none !important;
  border-top: 3px dashed #FF0090 !important;
  box-shadow: none !important;
  margin: 0 0 1.6em !important;
  padding: 1.4em 0 0 !important;
}

#outer #main .bio.module .heading,
#outer #main .bio.module h3.heading {
  background: transparent !important;
  border: none !important;
  color: #FF0090 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.62em !important;
  font-weight: bold !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  margin: 0 0 0.9em !important;
  padding: 0 !important;
}

#outer #main .bio.module blockquote.userstuff,
#outer #main .bio.module .userstuff,
#outer #main .bio.module .userstuff p {
  background: transparent !important;
  border: none !important;
  color: #FFFFFF !important;
  margin: 0 0 0.9em !important;
  padding: 0 !important;
}

#outer #main .bio.module .userstuff a {
  color: #B6FF00 !important;
}

#outer #main.home,
#outer #main.docs.index:not(.support):not(.guideline) {
  background-color: #0B0B0F !important;
  border: 3px solid #FF0090 !important;
  box-sizing: border-box !important;
}

#outer #main.home:before,
#outer #main.docs.index:not(.support):not(.guideline):before {
  content: "\0000A0" !important;
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  z-index: -1 !important;
  display: block !important;
  overflow: hidden !important;
  font-size: 0 !important;
  line-height: 0 !important;
  background-color: #0B0B0F !important;
  background-image: repeating-linear-gradient(45deg, rgba(182, 255, 0, 0.3) 0 6px, transparent 6px 24px) !important;
}

#outer #main.users-show:before {
  content: "xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605" !important;
  background-image: none !important;
  color: #FF0090 !important;
  font-size: 20px !important;
  line-height: 3 !important;
  letter-spacing: 0.5em !important;
}

#outer #inner:has(#dashboard.own) #main.pseuds-show:before,
#outer #inner:has(#dashboard.own) #main.profile-show:before,
#outer #inner:has(#dashboard.own) #main.works-index.dashboard:before,
#outer #inner:has(#dashboard.own) #main.bookmarks-index.dashboard:before,
#outer #inner:has(#dashboard.own) #main.series-index.dashboard:before,
#outer #inner:has(#dashboard.own) #main.collections-index.dashboard:before,
#outer #inner:has(#dashboard.own) #main.readings-index.dashboard:before {
  content: "xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605" !important;
  background-image: none !important;
  color: #FF0090 !important;
  font-size: 20px !important;
  line-height: 3 !important;
  letter-spacing: 0.5em !important;
}

#outer #main.home .favorite ul,
#outer #main.docs.index:not(.support) .favorite ul {
  display: block !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border-top: 2px solid rgba(255, 0, 144, 0.35) !important;
}

#outer #main.home .favorite li,
#outer #main.docs.index:not(.support) .favorite li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(255, 0, 144, 0.25) !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 1em !important;
}

#outer #main.home .favorite li a,
#outer #main.docs.index:not(.support) .favorite li a {
  display: block !important;
  position: relative !important;
  background: none !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  line-height: 1.5 !important;
  padding: 0.7em 0 0.7em 1.8em !important;
}

#outer #main.home .favorite li a:before,
#outer #main.docs.index:not(.support) .favorite li a:before {
  content: "\2605";
  position: absolute !important;
  left: 0 !important;
  top: 0.7em !important;
  color: #FF0090 !important;
  font-size: 0.9em !important;
  line-height: 1.5 !important;
}

#outer #main.home .favorite li a:hover,
#outer #main.docs.index:not(.support) .favorite li a:hover {
  background: none !important;
  color: #FF0090 !important;
  text-decoration: none !important;
}

#outer #main.home .favorite li a:hover:before,
#outer #main.docs.index:not(.support) .favorite li a:hover:before {
  color: #B6FF00 !important;
}

#outer #main li.blurb a,
#outer #main li.blurb a:link,
#outer #main li.blurb a:visited,
#outer #main li.comment a,
#outer #main li.comment a:link,
#outer #main li.comment a:visited,
#outer #main dl.meta a,
#outer #main dl.meta a:link,
#outer #main dl.meta a:visited,
#outer #main #workskin a,
#outer #main #workskin a:link,
#outer #main #workskin a:visited,
#outer #main .preface a,
#outer #main .preface a:link,
#outer #main .preface a:visited,
#outer #main .preface .byline a,
#outer #main .summary a,
#outer #main blockquote.userstuff a,
#outer #main .userstuff a,
#outer #main .userstuff a:link,
#outer #main .userstuff a:visited,
#outer #main.stats-index dl.statistics a,
#outer #main.stats-index .index a {
  color: #006E8A;
  text-decoration: none;
}

#outer #main li.blurb a:hover,
#outer #main li.blurb a:focus,
#outer #main li.comment a:hover,
#outer #main li.comment a:focus,
#outer #main dl.meta a:hover,
#outer #main dl.meta a:focus,
#outer #main #workskin a:hover,
#outer #main #workskin a:focus,
#outer #main .preface a:hover,
#outer #main .preface a:focus,
#outer #main .summary a:hover,
#outer #main .userstuff a:hover,
#outer #main .userstuff a:focus,
#outer #main.stats-index dl.statistics a:hover,
#outer #main.stats-index .index a:hover {
  color: #C4006F;
  text-decoration: underline;
}

#outer #main .preface .byline,
#outer #main .preface .byline a,
#outer #main .preface .byline a:link,
#outer #main .preface .byline a:visited,
#outer #main #workskin .byline,
#outer #main #workskin .byline a {
  color: #101014 !important;
}

#outer #main .preface .byline a:hover,
#outer #main #workskin .byline a:hover {
  color: #C4006F !important;
}

#outer #main li.blurb h5.byline,
#outer #main li.blurb h5.byline.heading,
#outer #main li.blurb .byline.heading,
#outer #main li.comment .byline.heading,
#outer #main #workskin h4.heading,
#outer #main #workskin h5.heading,
#outer #main #workskin h6.heading,
#outer #main .preface h4.heading,
#outer #main .preface h5.heading {
  color: #101014 !important;
}

#outer #main li.blurb h5.byline a,
#outer #main li.blurb h5.byline.heading a,
#outer #main li.blurb .byline.heading a {
  color: #006E8A !important;
}

#outer #main li.blurb h5.byline a:hover,
#outer #main li.blurb .byline.heading a:hover {
  color: #C4006F !important;
}

#outer #main dl.meta dt,
#outer #main dl.meta dl.stats dt,
#outer #main #workskin dl.stats dt,
#outer #main #workskin .datetime,
#outer #main .preface dl.stats dt,
#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.stats dt,
#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .inbox .posted,
#outer #main .inbox .datetime,
#outer #main .inbox .unread,
#outer #main .inbox span.unread,
#outer #main li.comment .unread,
#outer #main li.comment span.unread,
#outer #main .comment .actions .unread,
#outer #main .bookmark p.status span.text,
#outer #main .bookmark p.status .private .text {
  color: #55555F !important;
}

#outer #main ul.notes,
#outer #main ul.notes.module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 1em 0 1.4em !important;
  padding: 0 !important;
  list-style: none !important;
  color: #FFFFFF !important;
}

#outer #main ul.notes li {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 0 0.55em !important;
  padding: 0 !important;
  color: #FFFFFF !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.78em !important;
  line-height: 1.9 !important;
  letter-spacing: 0.04em !important;
}

#outer #main ul.notes li a,
#outer #main ul.notes li a:link,
#outer #main ul.notes li a:visited {
  background: transparent !important;
  color: #00E5FF !important;
}

#outer #main ul.notes li a:hover {
  color: #B6FF00 !important;
}

#outer #main ul.notes img.icon,
#outer #main ul.notes .icon img {
  display: inline-block !important;
  vertical-align: middle !important;
  width: auto !important;
  height: auto !important;
  max-width: 100px !important;
  max-height: 100px !important;
  margin: 0 0.8em 0 0 !important;
  padding: 0 !important;
  border: 3px solid #FF0090 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main .preface dl dt.summary,
#outer #main .preface dl dd.summary,
#outer #main .preface dl dt.notes,
#outer #main .preface dl dd.notes,
#outer #main .preface dt.summary,
#outer #main .preface dd.summary,
#outer #main .preface dt.notes,
#outer #main .preface dd.notes,
#outer #main form dl dt.summary,
#outer #main form dl dd.summary,
#outer #main form dl dt.notes,
#outer #main form dl dd.notes,
#outer #main fieldset dl dt.summary,
#outer #main fieldset dl dd.summary,
#outer #main fieldset dl dt.notes,
#outer #main fieldset dl dd.notes {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: auto !important;
  max-width: none !important;
  color: #FFFFFF !important;
}

#outer #main .preface dt.summary,
#outer #main .preface dt.notes,
#outer #main form dl dt.summary,
#outer #main form dl dt.notes,
#outer #main fieldset dl dt.summary,
#outer #main fieldset dl dt.notes {
  margin: 1.2em 0 0.4em !important;
  padding: 0 !important;
}

#outer #main .preface dd.summary,
#outer #main .preface dd.notes,
#outer #main form dl dd.summary,
#outer #main form dl dd.notes,
#outer #main fieldset dl dd.summary,
#outer #main fieldset dl dd.notes {
  margin: 0 0 1.2em !important;
  padding: 0 !important;
}

#outer #main dd.notes ul,
#outer #main dd.notes li {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  list-style: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  color: #FFFFFF !important;
}

#outer #main .preface dt.title,
#outer #main .preface dd.title,
#outer #main form dl dt.title,
#outer #main form dl dd.title,
#outer #main fieldset dl dt.title,
#outer #main fieldset dl dd.title {
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
  letter-spacing: normal !important;
  text-transform: none !important;
  text-align: left !important;
  text-shadow: none !important;
  background: none !important;
  color: #FFFFFF !important;
  padding: 0 !important;
}

#outer #main .preface dt.title,
#outer #main form dl dt.title,
#outer #main fieldset dl dt.title {
  margin: 1.2em 0 0.4em !important;
}

#outer #main .preface dd.title,
#outer #main form dl dd.title,
#outer #main fieldset dl dd.title {
  margin: 0 0 1.2em !important;
}

#outer #main .preface dt.title:after,
#outer #main .preface dd.title:after,
#outer #main form dl dt.title:after {
  content: none !important;
}

#outer #main .preface .character_counter,
#outer #main .preface .character_counter .value,
#outer #main .preface dd .character_counter,
#outer #main .preface dd .character_counter .value,
#outer #main form .character_counter,
#outer #main form .character_counter .value,
#outer #main fieldset .character_counter,
#outer #main fieldset .character_counter .value {
  background: transparent !important;
  color: #8A8A96 !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.08em !important;
  margin: 0.35em 0 0 !important;
}

#outer #main .preface dt.byline,
#outer #main .preface dd.byline,
#outer #main form dl dt.byline,
#outer #main form dl dd.byline,
#outer #main fieldset dl dt.byline,
#outer #main fieldset dl dd.byline {
  text-align: left !important;
  color: #FFFFFF !important;
}

#outer #inner #dashboard ~ #main {
  background-color: #0B0B0F !important;
  border: 3px solid #FF0090 !important;
  box-sizing: border-box !important;
}

#outer #inner #dashboard.own ~ #main:before {
  content: "xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605 xXx \2605" !important;
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  z-index: -1 !important;
  display: block !important;
  overflow: hidden !important;
  background-color: #0B0B0F !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  text-align: center !important;
  word-break: break-all !important;
  background-image: none !important;
  color: #FF0090 !important;
  font-size: 20px !important;
  line-height: 3 !important;
  letter-spacing: 0.5em !important;
}

#outer #inner #dashboard:not(.own) ~ #main:before {
  content: "\0000A0" !important;
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  z-index: -1 !important;
  display: block !important;
  overflow: hidden !important;
  background-color: #0B0B0F !important;
  font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  text-align: center !important;
  word-break: break-all !important;
  background-image: repeating-linear-gradient(45deg, rgba(255, 0, 144, 0.85) 0 34px, transparent 34px 68px),
    repeating-linear-gradient(-45deg, rgba(255, 0, 144, 0.85) 0 34px, transparent 34px 68px),
    repeating-linear-gradient(45deg, #B6FF00 0 3px, transparent 3px 96px),
    repeating-linear-gradient(-45deg, #B6FF00 0 3px, transparent 3px 96px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main.works-show,
#outer #main.chapters-show {
  background-color: transparent !important;
}

#outer #main.works-show:before,
#outer #main.chapters-show:before {
  content: "\0000A0" !important;
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  z-index: -1 !important;
  display: block !important;
  overflow: hidden !important;
  font-size: 0 !important;
  line-height: 0 !important;
  background-color: #0B0B0F !important;
  background-image: none !important;
}