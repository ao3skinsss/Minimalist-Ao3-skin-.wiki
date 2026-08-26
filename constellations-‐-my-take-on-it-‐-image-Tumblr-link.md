```css

```css

html {
  background: linear-gradient(to bottom, #02111f 0%, #010b15 100%) !important;
  background-repeat: no-repeat !important;
  background-color: #010b15 !important;
}

body {
  background: transparent !important;
  color: #b5c9d1;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
}

#outer,
#outer .wrapper,
#outer #main,
#outer #main .wrapper {
  background-color: transparent !important;
  background-image: none !important;
}

#outer {
  background-image: radial-gradient(1500px 560px at 50% 0px, rgba(16, 43, 69, 0.85) 0%, rgba(8, 32, 58, 0.45) 42%, rgba(2, 17, 31, 0) 72%) !important;
  background-repeat: no-repeat !important;
  background-position: center top !important;
}

.wrapper {
  box-shadow: none;
}

h1,
h2,
h3 {
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Didot LT STD", "Hoefler Text", Garamond, "Times New Roman", serif;
  font-weight: normal;
  color: #f4f7f8;
  text-shadow: 0 0 40px rgba(16, 43, 69, 0.95);
}

h4,
h5,
h6,
.heading {
  color: #cfe0e6;
  font-weight: normal;
}

a,
a:link,
a:visited {
  color: #cfe0e6;
  text-decoration: none;
}

a:hover,
a:focus {
  color: #fbc982;
  text-decoration: none;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.55);
}

#header {
  position: relative;
  background-color: #02111f;
  padding: 150px 0 0;
  box-shadow: none;
}

#header:before {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 260px;
  z-index: 0;
  background-image: url(https://64.media.tumblr.com/63bf19635cb65596c4b2061ddfd66017/0a5fdcc8905eab00-7a/s1280x1920/f5afaf760676e77cd773e32b05d20a5f6aeb4601.pnj);
  background-repeat: no-repeat;
  background-size: cover;
  background-position: center center;
}

#header:after {
  content: "";
  display: block;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 260px;
  z-index: 1;
  background: linear-gradient(to bottom, rgba(0, 19, 33, 0) 0%, rgba(0, 19, 33, 0.03) 52%, rgba(0, 19, 33, 0.1) 76%, rgba(0, 19, 33, 0.5) 92%, #001321 100%);
  background-repeat: no-repeat;
}

#header .heading {
  position: relative;
  z-index: 2;
}

#header .primary {
  position: relative;
  z-index: 3;
}

#header #small_login {
  position: relative;
  z-index: 5;
}

#header .user,
#header #greeting {
  position: relative;
  z-index: 6;
}

#header .logo,
#header img.logo,
#header .heading sup {
  display: none;
}

#header .heading {
  position: relative;
  float: none;
  text-align: center;
  line-height: 1.1;
  margin: 0 auto;
  padding: 0 1em;
}

#header .heading a {
  color: #f4f7f8;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Didot LT STD", "Hoefler Text", Garamond, "Times New Roman", serif;
  font-size: 2.45em;
  font-weight: normal;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  text-shadow: 0 0 30px rgba(251, 201, 130, 0.35),
    0 0 80px rgba(16, 43, 69, 0.95),
    0 2px 24px rgba(2, 17, 31, 0.9);
}

#header .heading a:hover,
#header .heading a:focus {
  color: #fbc982;
  text-decoration: none;
  text-shadow: 0 0 34px rgba(251, 201, 130, 0.6), 0 0 80px rgba(16, 43, 69, 0.95);
}

#header .primary {
  background: transparent;
  background-image: linear-gradient(to right, rgba(2, 17, 31, 0) 0%, rgba(251, 201, 130, 0.28) 22%, rgba(251, 201, 130, 0.28) 78%, rgba(2, 17, 31, 0) 100%);
  background-repeat: no-repeat;
  background-size: 100% 1px;
  background-position: center top;
  border: none;
  box-shadow: none;
  float: none;
  text-align: center;
  margin: 1.6em 0 0;
  padding: 0.85em 0 0.7em;
}

#header .primary > li,
#header .primary > .search,
#header .primary > li.search {
  float: none;
  display: inline-block;
  vertical-align: middle;
}

#header .primary a,
#header .primary a:link,
#header .primary a:visited,
#header .user a,
#header .user a:link,
#header .user a:visited,
#header #greeting a,
#header .primary input,
#header .primary button {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.3em 0.5em !important;
}

#header .primary a,
#header .user a,
#header #greeting a {
  color: rgba(181, 201, 209, 0.62);
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  font-size: 0.68em;
}

#header .user a,
#header .user a:link,
#header .user a:visited,
#header #greeting a,
#header #greeting a:link,
#header #greeting a:visited {
  color: #e9eef1 !important;
  text-shadow: 0 0 5px #001321, 0 0 10px #001321, 0 0 20px rgba(0, 19, 33, 0.9), 0 1px 2px #001321 !important;
}

#header .user a:hover,
#header #greeting a:hover {
  color: #fbc982 !important;
  text-shadow: 0 0 5px #001321, 0 0 10px #001321, 0 0 18px rgba(251, 201, 130, 0.75) !important;
}

#header .primary a:hover,
#header .primary a:focus,
#header .primary .dropdown:hover > a,
#header .primary .open > a {
  background: transparent;
  color: #fbc982;
  text-decoration: none;
  text-shadow: 0 0 18px rgba(251, 201, 130, 0.7);
}

#header li:hover > .menu,
#header li:hover > ul.menu,
#header .dropdown:hover > .menu,
#header li.dropdown:hover > .menu,
#header .dropdown:hover > .dropdown-menu,
#header .open > .menu,
#header li.open > .menu,
#header .dropdown.open > .menu,
#header .dropdown.open > .dropdown-menu {
  display: block !important;
  visibility: visible !important;
  opacity: 1 !important;
}

#header .dropdown:hover,
#header li.dropdown:hover,
#header .open,
#header li.open {
  z-index: 40 !important;
}

#header .dropdown,
#header li.dropdown,
#header .open,
#header li.open {
  position: relative !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#header .dropdown > a,
#header .dropdown:hover > a,
#header .open > a,
#header .dropdown.open > a,
#header .dropdown > a:hover,
#header .dropdown > a:focus {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #fbc982 !important;
  text-shadow: 0 0 18px rgba(251, 201, 130, 0.7) !important;
}

#header .menu,
#header .dropdown-menu,
#header .primary .menu,
#header ul.menu,
#header #user_nav .menu {
  background: #0a2137 !important;
  background-image: linear-gradient(to bottom, #102c47, #061a2c) !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 0 26px 60px -18px rgba(0, 0, 0, 0.9), 0 0 40px -14px rgba(251, 201, 130, 0.2) !important;
  position: absolute !important;
  top: 100% !important;
  bottom: auto !important;
  margin-top: 0 !important;
  z-index: 50 !important;
  width: auto !important;
  min-width: 220px !important;
  max-width: none !important;
  padding: 0.3em 0 !important;
  text-align: left !important;
}

#header .menu li,
#header .dropdown-menu li,
#header .primary .menu li,
#header ul.menu li,
#header #user_nav .menu li {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
  text-align: left !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.08) !important;
}

#header .menu li:last-child,
#header ul.menu li:last-child {
  border-bottom: none !important;
}

#header .menu a,
#header .dropdown-menu a,
#header .primary .menu a,
#header ul.menu a,
#header #user_nav .menu a {
  display: block !important;
  float: none !important;
  width: auto !important;
  padding: 0.62em 1.4em !important;
  margin: 0 !important;
  white-space: nowrap !important;
  background: transparent !important;
  background-image: none !important;
  color: #cfe0e6 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.64em !important;
}

#header .menu a:hover,
#header .menu a:focus,
#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: rgba(251, 201, 130, 0.14) !important;
  color: #fbc982 !important;
  text-decoration: none !important;
}

#header .search input,
#header #site_search input {
  background: transparent;
  border: none;
  border-radius: 0;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.64em !important;
  color: #cfe0e6 !important;
  text-align: center;
}

#header .search,
#header .search:hover,
#header .search:focus,
#header #site_search,
#header #site_search:hover,
#header #site_search:focus {
  background: transparent !important;
  background-image: linear-gradient(to right, rgba(2, 17, 31, 0), rgba(251, 201, 130, 0.4), rgba(2, 17, 31, 0)) !important;
  background-repeat: no-repeat !important;
  background-size: 100% 1px !important;
  background-position: center bottom !important;
  border: none !important;
  box-shadow: none !important;
}

#header .search input:hover,
#header .search input:focus,
#header #site_search input:hover,
#header #site_search input:focus {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  outline: none !important;
  color: #fbc982 !important;
}

#header .user,
#header #greeting {
  opacity: 1;
  text-align: right;
  padding-right: 1.4em;
}

#header .user > li,
#header #greeting > li {
  display: inline-block;
  float: none;
  vertical-align: middle;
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
  color: #fbc982 !important;
  text-decoration: none !important;
}

#header #greeting p.icon img,
#header #greeting .icon img,
#header #greeting img,
#header #user_nav .icon img,
#header .user .icon img,
#header .user img,
#header .icon img {
  width: auto !important;
  height: auto !important;
  max-width: 20px !important;
  max-height: 20px !important;
  vertical-align: middle !important;
  border-radius: 50% !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.4), 0 0 20px -4px rgba(251, 201, 130, 0.5) !important;
}

#header #greeting p.icon,
#header #greeting .icon,
#header .user p.icon,
#header p.icon {
  display: inline-block !important;
  width: auto !important;
  max-width: 24px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  background: transparent !important;
  border: none !important;
}

#header #greeting,
#header #greeting .icon,
#header .user .icon {
  vertical-align: middle !important;
  line-height: 1 !important;
}

#header .primary > li > a,
#header .primary > li > a:link,
#header .primary > li > a:visited,
#header .user > li > a,
#header .user > li > a:link,
#header .user > li > a:visited,
#header li.dropdown > a,
#header li.dropdown > a:link,
#header li.dropdown > a:visited,
#header #greeting > a,
#header #greeting > a:link,
#header #greeting > a:visited {
  display: inline-block !important;
  line-height: 20px !important;
  padding-top: 9px !important;
  padding-bottom: 9px !important;
}

#small_login {
  background: #0a2137;
  background-image: linear-gradient(to bottom, #102c47, #061a2c);
  border: none;
  border-top: 1px solid rgba(251, 201, 130, 0.3);
  box-shadow: 0 26px 60px -18px rgba(0, 0, 0, 0.9);
  text-align: left;
}

#outer #header h2.collections {
  background: rgba(251, 201, 130, 0.16) !important;
  background-image: none !important;
  color: #fbc982 !important;
  border: none !important;
  border-radius: 0 !important;
  text-shadow: none !important;
}

#outer #dashboard,
#outer #dashboard.region.own,
#outer #inner #dashboard,
#dashboard,
#dashboard.region.own {
  background-color: rgba(16, 43, 69, 0.28) !important;
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.5), rgba(5, 21, 34, 0)) !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.18) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.3em 1.3em 1.6em !important;
  box-sizing: border-box !important;
}

#outer #dashboard:before,
#outer #dashboard:after,
#dashboard:before,
#dashboard:after {
  display: none !important;
  content: none !important;
}

#dashboard,
#dashboard ul,
#dashboard li {
  border: none;
  background: transparent;
}

#dashboard a {
  color: rgba(181, 201, 209, 0.72);
  background: transparent;
  border: none;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.22em;
  font-size: 0.64em;
}

#dashboard a:hover,
#dashboard a:focus {
  color: #fbc982;
  background: transparent;
  text-decoration: none;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.6);
}

#dashboard .heading,
#dashboard h4.heading,
#dashboard h4.landmark.heading {
  background: transparent !important;
  background-image: none !important;
  color: #fbc982 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: 0 0 22px rgba(251, 201, 130, 0.3) !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  font-size: 1.15em !important;
  font-weight: normal !important;
  padding: 0.5em 0 0.4em !important;
  margin: 1.3em 0 0.3em !important;
}

#dashboard .heading a,
#dashboard h4.heading a {
  background: transparent !important;
  color: #fbc982 !important;
}

#dashboard .current,
#dashboard span.current {
  display: block !important;
  background-color: rgba(251, 201, 130, 0.09) !important;
  background-image: linear-gradient(to right, rgba(251, 201, 130, 0.18), rgba(251, 201, 130, 0)) !important;
  color: #fbc982 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  padding: 0.45em 0.7em !important;
}

#dashboard .current a {
  background: transparent !important;
  color: #fbc982 !important;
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
#outer #dashboard > h4.landmark.heading,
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
  background-image: none !important;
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
  border: none !important;
  border-top: 1px solid rgba(181, 201, 209, 0.1) !important;
  margin: 1em 0 0 0 !important;
  padding: 0.8em 0 0 0 !important;
}

#outer #dashboard ul.navigation.actions:first-of-type,
#dashboard ul.navigation.actions:first-of-type {
  border-top: none !important;
  margin-top: 0 !important;
  padding-top: 0 !important;
}

#main {
  max-width: 74em;
  margin: 0 auto;
  padding: 2.2em 3% 6em;
  border: none;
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
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Didot LT STD", "Hoefler Text", Garamond, serif;
  font-size: 2.05em;
  font-weight: normal;
  text-align: center;
  letter-spacing: 0.03em;
  margin: 0.9em 0 0.3em;
  color: #f4f7f8;
  text-shadow: 0 0 44px rgba(16, 43, 69, 0.95);
}

#main h2.heading:not(.landmark):after {
  content: "";
  display: block;
  width: 250px;
  height: 10px;
  margin: 1.25em auto 1.7em;
  background: radial-gradient(circle 4px at 9px 5px, #fbc982 1.9px, transparent 2.4px),
    radial-gradient(circle 4px at 78px 5px, #fbc982 1.4px, transparent 1.9px),
    radial-gradient(circle 5px at 125px 5px, #fbc982 2.6px, transparent 3.1px),
    radial-gradient(circle 4px at 182px 5px, #fbc982 1.4px, transparent 1.9px),
    radial-gradient(circle 4px at 241px 5px, #fbc982 1.9px, transparent 2.4px),
    linear-gradient(to bottom, transparent 4px, rgba(251, 201, 130, 0.4) 4px, rgba(251, 201, 130, 0.4) 5px, transparent 5px);
  background-repeat: no-repeat;
}

#outer #main > h3.heading:not(.landmark):after,
#outer #main > .wrapper > h3.heading:not(.landmark):after,
#outer #main #workskin h3:not(.landmark):after {
  content: "";
  display: block;
  width: 116px;
  height: 10px;
  background: radial-gradient(circle 1.9px at 6px 5px, rgba(251, 201, 130, 0.85) 1.3px, rgba(251, 201, 130, 0) 1.8px),
    radial-gradient(circle 2.7px at 52px 5px, rgba(251, 201, 130, 0.85) 2.1px, rgba(251, 201, 130, 0) 2.6px),
    radial-gradient(circle 1.9px at 110px 5px, rgba(251, 201, 130, 0.85) 1.3px, rgba(251, 201, 130, 0) 1.8px),
    linear-gradient(to bottom, rgba(251, 201, 130, 0) 4px, rgba(251, 201, 130, 0.34) 4px, rgba(251, 201, 130, 0.34) 5px, rgba(251, 201, 130, 0) 5px);
  background-repeat: no-repeat;
  margin: 1em auto 1.35em;
}

#outer #main #workskin h4:not(.landmark):after,
#outer #main .userstuff h4:not(.landmark):after {
  content: "";
  display: block;
  width: 38px;
  height: 10px;
  background: radial-gradient(circle 1.7px at 4px 5px, rgba(251, 201, 130, 0.6) 1.1px, rgba(251, 201, 130, 0) 1.6px),
    radial-gradient(circle 1.7px at 34px 5px, rgba(251, 201, 130, 0.6) 1.1px, rgba(251, 201, 130, 0) 1.6px),
    linear-gradient(to bottom, rgba(251, 201, 130, 0) 4px, rgba(251, 201, 130, 0.24) 4px, rgba(251, 201, 130, 0.24) 5px, rgba(251, 201, 130, 0) 5px);
  background-repeat: no-repeat;
  margin: 0.85em auto 1.15em;
}

#outer #main h3.byline:after,
#outer #main h4.byline:after,
#outer #main .module h3.heading:after,
#outer #main .summary h3.heading:after,
#outer #main .notes h3.heading:after,
#outer #main .preface > h3.heading:after,
#outer #main #feedback h3:after,
#outer #main .filters h3:after,
#outer #main fieldset h3:after,
#outer #main .blurb h3:after,
#outer #main .blurb h4:after {
  content: none !important;
}

#outer #main .preface .byline,
#outer #main .preface h3.byline {
  text-align: center !important;
  margin: 0.9em 0 0 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.3em !important;
  font-size: 0.7em !important;
  font-weight: normal !important;
  color: rgba(181, 201, 209, 0.5) !important;
  text-shadow: none !important;
}

#outer #main .preface .byline a,
#outer #main .preface .byline a:link,
#outer #main .preface .byline a:visited {
  color: #e5ae69 !important;
}

#outer #main .preface .byline a:hover {
  color: #fbc982 !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.55) !important;
}

#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading {
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif;
  font-weight: normal;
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
#outer #main button[type="submit"],
#outer #main .pagination button,
#outer #main .button {
  appearance: none !important;
  background-color: #001321 !important;
  background-image: linear-gradient(to bottom, #04203a, #001321) !important;
  border: 1px solid rgba(251, 201, 130, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #fbc982 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  padding: 0.72em 1.5em !important;
  text-decoration: none !important;
}

#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination button:hover,
#outer #main button[type="submit"]:hover {
  background-color: #fbc982 !important;
  background-image: linear-gradient(to bottom, #fbc982, #e5ae69) !important;
  border-color: #fbc982 !important;
  color: #001321 !important;
  box-shadow: 0 0 28px -4px rgba(251, 201, 130, 0.55) !important;
  text-decoration: none !important;
  text-shadow: none !important;
}

#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .navigation .current a {
  background-color: #fbc982 !important;
  background-image: linear-gradient(to bottom, #fbc982, #e5ae69) !important;
  color: #001321 !important;
  border: 1px solid #fbc982 !important;
  border-radius: 0 !important;
  box-shadow: 0 0 26px -6px rgba(251, 201, 130, 0.5) !important;
  text-shadow: none !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  padding: 0.72em 1.5em !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #02111f !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.3 !important;
  cursor: default !important;
  color: rgba(181, 201, 209, 0.4) !important;
}

#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover {
  background-image: linear-gradient(to bottom, #04203a, #001321) !important;
  background-color: #001321 !important;
  border-color: rgba(251, 201, 130, 0.2) !important;
  color: rgba(181, 201, 209, 0.4) !important;
  box-shadow: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main .actions .action,
#outer #main .actions button,
#outer #main .actions input,
#outer #main .navigation a,
#outer #main .pagination a,
#outer #main .pagination .current {
  display: inline-block !important;
  vertical-align: middle !important;
  line-height: 1.25 !important;
  height: auto !important;
  min-height: 0 !important;
  box-sizing: border-box !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  line-height: 1.25 !important;
}

.pagination {
  text-align: center;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination {
  margin: 1.6em 0 !important;
  padding: 0 !important;
}

#outer #main .pagination li,
#outer #main ol.pagination li,
#outer #main ul.pagination li {
  display: inline-block !important;
  float: none !important;
  margin: 0 0.18em 0.4em 0.18em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  vertical-align: middle !important;
}

#outer #main .pagination li.previous,
#outer #main .pagination li.next,
#outer #main .pagination li.gap {
  color: rgba(181, 201, 209, 0.35) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.66em !important;
}

.pagination a {
  color: rgba(181, 201, 209, 0.7);
}

#outer #main .pagination li:not([class]) > a:not(.current),
#outer #main .pagination .current {
  position: relative !important;
  z-index: 1 !important;
  background: none !important;
  background-color: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0.5em 0.62em !important;
  color: rgba(198, 216, 224, 0.88) !important;
  text-shadow: 0 1px 5px rgba(0, 8, 16, 0.95) !important;
}

#outer #main .pagination .current {
  color: #04121d !important;
  font-weight: 700 !important;
  text-shadow: none !important;
}

#outer #main .pagination li:not([class]) > a:not(.current):before,
#outer #main .pagination .current:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 50% !important;
  left: 50% !important;
  margin: -14px 0 0 -14px !important;
  z-index: -1 !important;
}

#outer #main .pagination .current:before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.7), inset 0.0px 0 0 0 rgba(6, 20, 34, 0.9), 0 0 18px rgba(251, 201, 130, 0.5) !important;
}

#outer #main .pagination li:nth-child(2):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 26.6px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(3):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 23.5px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(4):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 20.1px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(5):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 16.1px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(6):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 11.0px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(7):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 6.5px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(8):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset -11.0px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(9):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset -16.1px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(10):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset -20.1px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(11):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset -23.5px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main .pagination li:nth-child(12):not([class]) > a:not(.current):before {
  width: 28px !important;
  height: 28px !important;
  border-radius: 50% !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset -26.6px 0 0 0 rgba(6, 20, 34, 0.9) !important;
  opacity: 0.3 !important;
}

#outer #main ul.work.navigation.actions,
#outer #main .feedback > ul.actions {
  text-align: center !important;
  margin: 0 0 1.7em 0 !important;
  padding: 0 !important;
}

#outer #main ul.navigation.actions > li,
#outer #main ul.work.navigation.actions > li,
#outer #main .feedback > ul.actions > li {
  display: inline-block !important;
  float: none !important;
  margin: 0 0.22em 0.45em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  vertical-align: top !important;
}

#outer #main fieldset legend {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  color: #fbc982 !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  font-size: 1.4em !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  text-shadow: 0 0 24px rgba(251, 201, 130, 0.28) !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  appearance: none !important;
  display: inline-block !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
  background-color: #001321 !important;
  background-image: linear-gradient(to bottom, #04203a, #001321) !important;
  border: 1px solid rgba(251, 201, 130, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #fbc982 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.46em !important;
  padding: 0.72em 1.5em !important;
}

#outer #main fieldset legend .action:hover,
#outer #main fieldset legend .action:focus {
  background: #fbc982 !important;
  background-image: none !important;
  color: #02111f !important;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  background: #0a2137 !important;
  background-image: linear-gradient(to bottom, #102c47, #061a2c) !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: 0 26px 60px -18px rgba(0, 0, 0, 0.9) !important;
}

#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  background: transparent !important;
  border: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  background: transparent !important;
  color: #cfe0e6 !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: rgba(251, 201, 130, 0.14) !important;
  color: #fbc982 !important;
  text-decoration: none !important;
}

#outer #main li.blurb {
  display: flow-root;
  position: relative !important;
  background-color: #0b2138 !important;
  background-image: linear-gradient(to bottom, #0e2840, #071929) !important;
  border: none;
  border-top: 1px solid rgba(251, 201, 130, 0.16);
  border-radius: 0;
  box-shadow: 0 26px 50px -34px rgba(0, 0, 0, 1),
    inset 0 -70px 90px -70px rgba(251, 201, 130, 0.32);
  padding: 2.1em 2.4em 2em;
  margin: 0 0 1.6em;
}

#outer #main li.blurb:hover {
  background-color: #123050 !important;
  background-image: linear-gradient(to bottom, #123150, #0a1e30) !important;
  box-shadow: 0 30px 60px -30px rgba(0, 0, 0, 1),
    inset 0 -80px 100px -70px rgba(251, 201, 130, 0.55),
    0 0 36px -8px rgba(251, 201, 130, 0.16);
}

#outer #main .blurb .header,
#outer #main .blurb .header .heading,
#outer #main .blurb h4.heading,
#outer #main .blurb h5.heading,
#outer #main .blurb h5.fandoms,
#outer #main .blurb h6.heading {
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  width: auto !important;
  max-width: 100% !important;
  float: none !important;
  text-align: center !important;
}

#outer #main .blurb .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  text-align: center !important;
}

#outer #main li.blurb .header,
#outer #main li.blurb .header.module,
#outer #main li.blurb .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.heading,
#outer #main li.blurb h6.heading,
#outer #main li.blurb .module,
#outer #main li.blurb p,
#outer #main li.blurb p.icon,
#outer #main li.blurb p.stats,
#outer #main li.blurb p.status,
#outer #main li.blurb .footer,
#outer #main li.blurb blockquote,
#outer #main li.blurb hr,
#outer #main .bookmark .user .heading,
#outer #main .bookmark .user p {
  border: none !important;
  box-shadow: none !important;
}

#outer #main li.blurb hr,
#outer #main .bookmark .user hr {
  display: none !important;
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
  display: block !important;
  order: -1 !important;
  margin: 0 auto 17.6px auto !important;
  padding: 0 !important;
  text-align: center !important;
  list-style: none !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 1.4em 0.3em 0 !important;
  padding: 0 !important;
  line-height: 1.5 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb ul.required-tags li:last-child {
  margin-right: 0 !important;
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
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  padding: 0 !important;
  border: 0 !important;
  margin: 0 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 10px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  white-space: normal !important;
  color: rgba(181, 201, 209, 0.55) !important;
}

#outer #main .blurb .required-tags .rating-explicit .text,
#outer #main .blurb .required-tags .rating-mature .text {
  color: #e5ae69 !important;
}

#outer #main .blurb .required-tags .rating-explicit .text {
  text-shadow: 0 0 14px rgba(229, 174, 105, 0.4) !important;
}

#outer #main .blurb .required-tags .rating-notrated .text,
#outer #main .blurb .required-tags .rating-none .text,
#outer #main .blurb .required-tags .warning-no .text,
#outer #main .blurb .required-tags .category-none .text {
  color: rgba(181, 201, 209, 0.4) !important;
}

#outer #main .blurb .required-tags .warning-yes .text {
  color: #d9808c !important;
}

#outer #main .blurb .required-tags .warning-choosenotto .text {
  color: #fbc982 !important;
}

#outer #main .blurb .required-tags .complete-yes .text {
  color: #8cbfa3 !important;
}

#outer #main .blurb .required-tags .complete-no .text {
  color: #c9a3b4 !important;
}

#outer #main .blurb .required-tags .complete-yes .text:before {
  content: "" !important;
  display: inline-block !important;
  width: 11px !important;
  height: 11px !important;
  border-radius: 50% !important;
  vertical-align: -1px !important;
  margin-right: 7px !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 0.0px 0 0 0 rgba(2, 15, 26, 0.95) !important;
}

#outer #main .blurb .required-tags .complete-no .text:before {
  content: "" !important;
  display: inline-block !important;
  width: 11px !important;
  height: 11px !important;
  border-radius: 50% !important;
  vertical-align: -1px !important;
  margin-right: 7px !important;
  background: radial-gradient(72% 72% at 34% 30%, #f7f0dd 0%, #e4d7ba 40%, #c4b28c 78%, #96835f 100%) !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 6.2px 0 0 0 rgba(2, 15, 26, 0.95) !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb h4.heading {
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  font-size: 10px !important;
  font-weight: normal !important;
  letter-spacing: 0.3em !important;
  text-transform: uppercase !important;
  color: rgba(181, 201, 209, 0.5) !important;
  line-height: 1.7 !important;
  font-style: normal !important;
  vertical-align: baseline !important;
  word-spacing: 0.1em !important;
  margin: 0 !important;
  text-align: center !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h4.heading a:first-of-type:link,
#outer #main .blurb h4.heading a:first-of-type:visited {
  display: block !important;
  position: relative !important;
  width: auto !important;
  margin: 0 0 6px 0 !important;
  text-align: center !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Didot LT STD", "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  font-size: 31px !important;
  line-height: 1.18 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
  color: #f4f7f8 !important;
  border: none !important;
  padding: 0 !important;
  text-shadow: 0 0 34px rgba(16, 43, 69, 0.95) !important;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #fbc982 !important;
  text-decoration: none !important;
  text-shadow: 0 0 30px rgba(251, 201, 130, 0.4) !important;
}

#outer #main .blurb h4.heading a:first-of-type:visited {
  color: #9fb2ba !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  display: inline !important;
  font-size: 10px !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.3em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  vertical-align: baseline !important;
  color: #e5ae69 !important;
  text-decoration: none !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover,
#outer #main .blurb h4.heading a:not(:first-of-type):hover {
  color: #fbc982 !important;
}

#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag,
#outer #main dl.meta dd.fandom,
#outer #main dl.meta dd.fandom a,
#outer #main dl.meta dd.fandom a.tag {
  color: #8cbfa3 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 10px !important;
  font-weight: normal !important;
}

#outer #main .blurb h5.fandoms {
  margin-top: 0.7em !important;
  text-align: center !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #fbc982 !important;
}

#outer #main .blurb .datetime {
  position: static !important;
  display: block !important;
  order: -3 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  margin: 0.8em 0 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
  color: rgba(181, 201, 209, 0.34) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 9px !important;
  line-height: 1.4 !important;
  white-space: nowrap !important;
}

#outer #main .blurb p.status,
#outer #main .bookmark p.status,
#outer #main li.bookmark.blurb p.status {
  position: static !important;
  display: block !important;
  order: -2 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  margin: 0 0 0.7em 0 !important;
  padding: 0 !important;
  text-align: center !important;
  line-height: 1.4 !important;
}

#outer #main .blurb .tags {
  text-align: center !important;
  margin-top: 1em !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag {
  color: rgba(181, 201, 209, 0.62) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
  font-size: 0.94em !important;
  font-weight: normal !important;
  text-decoration: none !important;
  background: none !important;
}

#outer #main .blurb .tags li.relationships a {
  text-transform: none !important;
  font-weight: normal !important;
  color: #e5edf0 !important;
}

#outer #main .blurb .tags li.characters a {
  color: rgba(181, 201, 209, 0.72) !important;
}

#outer #main .blurb .tags li.freeforms,
#outer #main .blurb .tags li.freeforms a {
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.01em !important;
  font-size: 0.94em !important;
  color: rgba(181, 201, 209, 0.55) !important;
}

#outer #main .blurb .tags li.warnings,
#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #d9808c !important;
  text-transform: none !important;
  font-weight: normal !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"] {
  color: rgba(181, 201, 209, 0.4) !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Choose"] {
  color: #fbc982 !important;
}

#outer #main .blurb ul.tags li:after,
#outer #main .blurb ul.tags.commas li:after {
  content: " \2726 " !important;
  color: rgba(251, 201, 130, 0.5) !important;
  opacity: 1 !important;
  padding: 0 0.1em !important;
  font-style: normal !important;
}

#outer #main .blurb ul.tags li:last-child:after,
#outer #main .blurb ul.tags.commas li:last-child:after {
  content: "" !important;
  padding: 0 !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-style: normal !important;
  color: #c8d8dd !important;
  font-size: 1.02em !important;
  line-height: 1.9 !important;
  border: none !important;
  padding-left: 0 !important;
  text-align: left !important;
}

#outer #main .blurb .summary {
  max-width: 100% !important;
  margin: 1.2em 0 0 0 !important;
}

#outer #main .blurb dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: center !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline-block !important;
  float: none !important;
  border: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  color: rgba(181, 201, 209, 0.45) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
  line-height: 1.9 !important;
  white-space: nowrap !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dd {
  margin-right: 1.5em !important;
  color: #fbc982 !important;
  letter-spacing: 0.08em !important;
  font-size: 0.72em !important;
  text-shadow: 0 0 14px rgba(251, 201, 130, 0.3) !important;
}

#outer #main .blurb dl.stats dd a {
  color: #fbc982 !important;
}

#outer #main li.blurb ul.actions,
#outer #main li.blurb .actions,
#outer #main li.blurb .navigation.actions {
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
  margin: 1.5em 0 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
  box-sizing: border-box !important;
  line-height: 1.25 !important;
  overflow: visible !important;
}

#outer #main li.blurb ul.actions li,
#outer #main li.blurb .actions li {
  position: static !important;
  float: none !important;
  display: inline-block !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0.45em 0.22em 0 0.22em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  line-height: 1.25 !important;
  vertical-align: top !important;
}

#outer #main li.blurb .actions a,
#outer #main li.blurb .actions input,
#outer #main li.blurb .actions button,
#outer #main li.blurb .actions .action {
  display: inline-block !important;
  float: none !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb > form,
#outer #main li.blurb form.button_to,
#outer #main li.blurb div.button_to,
#outer #main li.blurb > p.actions,
#outer #main li.blurb > ul.actions,
#outer #main li.blurb > .actions,
#outer #main li.blurb h4.viewed {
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
  margin: 1.3em 0 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
  background: transparent !important;
  border: none !important;
  box-sizing: border-box !important;
}

#outer #main li.blurb form.button_to input[type="submit"],
#outer #main li.blurb form.button_to button {
  float: none !important;
  display: inline-block !important;
  max-width: 100% !important;
  white-space: normal !important;
}

#outer #main li.blurb h4.viewed {
  text-align: center !important;
  color: rgba(181, 201, 209, 0.42) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
}

#outer a.tag {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
  font-size: 1em !important;
  font-weight: normal !important;
  color: rgba(181, 201, 209, 0.7) !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer li:hover > a.tag {
  background: transparent !important;
  color: #fbc982 !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.6) !important;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #0a2137;
  color: #cfe0e6;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: rgba(251, 201, 130, 0.16);
  color: #fbc982;
}

li.added.tag,
#outer #main form li.added.tag,
#outer #main li.added.tag {
  background: rgba(251, 201, 130, 0.12) !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #cfe0e6 !important;
}

#outer #main.filtered,
#outer #main.filtered > .wrapper {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  overflow: visible !important;
  column-gap: 2.6em !important;
}

#outer #main.filtered {
  max-width: 86em !important;
}

#outer #main.filtered > *,
#outer #main.filtered > .wrapper > * {
  flex: 0 0 100%;
  max-width: 100%;
  min-width: 0;
}

#outer #main.filtered > .wrapper {
  flex: 1 1 100% !important;
  max-width: 100% !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > .wrapper > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > .wrapper > ol.index,
#outer #main.filtered > ul.index,
#outer #main.filtered > .wrapper > ul.index,
#outer #main.filtered > ol.work.index,
#outer #main.filtered > .wrapper > ol.work.index,
#outer #main.filtered > ul.work.index,
#outer #main.filtered > .wrapper > ul.work.index,
#outer #main.filtered > ol.bookmark.index,
#outer #main.filtered > .wrapper > ol.bookmark.index,
#outer #main.filtered > ol.index.group,
#outer #main.filtered > .wrapper > ol.index.group {
  flex: 20 1 480px !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  order: 2 !important;
  float: none !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
}

#outer #main.filtered > .filters,
#outer #main.filtered > .wrapper > .filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > .wrapper > #work-filters,
#outer #main.filtered > #bookmark-filters,
#outer #main.filtered > .wrapper > #bookmark-filters,
#outer #main.filtered > form.filters,
#outer #main.filtered > .wrapper > form.filters {
  flex: 1 1 304px !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  order: 3 !important;
  float: none !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 1em !important;
}

#outer #main.filtered > .pagination,
#outer #main.filtered > .wrapper > .pagination {
  order: 4 !important;
}

#outer #main.filtered > .pagination:first-of-type,
#outer #main.filtered > .wrapper > .pagination:first-of-type {
  order: 0 !important;
}

#outer #main.filtered .filters .index,
#outer #main.filtered .filters ul,
#outer #main.filtered .filters ol,
#outer #main.filtered .filters li,
#outer #main.filtered #work-filters ul,
#outer #main.filtered #work-filters li,
#outer #main.filtered #bookmark-filters ul,
#outer #main.filtered #bookmark-filters li,
#outer #main #work-filters .index,
#outer #main #bookmark-filters .index {
  margin-left: 0 !important;
  margin-right: 0 !important;
  width: auto !important;
  max-width: 100% !important;
  float: none !important;
}

#outer #main #work-filters,
#outer #main #work-filters *,
#outer #main #bookmark-filters,
#outer #main #bookmark-filters *,
#outer #main.filtered .filters,
#outer #main.filtered .filters * {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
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
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main #inbox-filters {
  padding: 0.4em 0 2em !important;
  box-sizing: border-box !important;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  background: #02111f !important;
  background-color: #02111f !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.2em 1.2em 2.4em !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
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

#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #fbc982 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
}

#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend,
#outer #main .filters .heading,
#outer #main .filters legend {
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  font-weight: normal !important;
  font-size: 1.12em !important;
  color: #fbc982 !important;
  text-shadow: 0 0 22px rgba(251, 201, 130, 0.28) !important;
}

#outer #main .filters,
#outer #main .filters .expander,
#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main .filters label {
  color: #b5c9d1 !important;
}

#outer #main .filters dl > dt,
#outer #main #work-filters dl > dt,
#outer #main #bookmark-filters dl > dt {
  color: #cfe0e6 !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  font-size: 1.05em !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  margin: 1.5em 0 0.45em !important;
  text-shadow: none !important;
}

#outer #main .filters dl > dd,
#outer #main #work-filters dl > dd,
#outer #main #bookmark-filters dl > dd {
  margin-bottom: 0.9em !important;
}

#outer #main .filters li,
#outer #main #work-filters li,
#outer #main #bookmark-filters li {
  padding: 0.16em 0 !important;
  line-height: 1.45 !important;
}

#outer #main .filters h5.heading,
#outer #main #work-filters h5.heading,
#outer #main #bookmark-filters h5.heading {
  margin: 1.9em 0 0.3em !important;
}

#outer #main .filters fieldset.sort h5.heading:first-child,
#outer #main #work-filters fieldset.sort h5.heading {
  margin-top: 0.6em !important;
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

#outer #main .filters p.filtered.actions,
#outer #main .filters dd.submit.actions {
  text-align: center !important;
  margin-left: 0 !important;
  width: auto !important;
}

#outer #main .filters ul.expandable,
#outer #main .filters ul.expandable.secondary,
#outer #main #work-filters ul.expandable.secondary,
#outer #main #bookmark-filters ul.expandable.secondary {
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
}

.filters .indicator:before {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #fbc982 !important;
  box-shadow: none !important;
}

.filters [type="radio"] + .indicator:before {
  border-radius: 50% !important;
}

.filters [type="checkbox"]:checked + .indicator:before,
.filters [type="radio"]:checked + .indicator:before {
  background: #fbc982 !important;
  background-image: none !important;
  border-color: #fbc982 !important;
  box-shadow: 0 0 14px rgba(251, 201, 130, 0.6) !important;
}

.filters .exclude [type="checkbox"]:checked + .indicator:before {
  background: #d9808c !important;
  background-image: none !important;
  border-color: #d9808c !important;
  box-shadow: 0 0 14px rgba(217, 128, 140, 0.5) !important;
}

dl.meta {
  background-color: rgba(16, 43, 69, 0.4);
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.62), rgba(5, 21, 34, 0.32));
  border: none;
  border-top: 1px solid rgba(251, 201, 130, 0.16);
  border-radius: 0;
  box-shadow: none;
  padding: 1.7em 1.8em;
  font-size: 0.96em;
}

#outer #main dl.meta {
  display: flow-root !important;
}

#outer #main dl.meta dt,
#outer #main dl.meta dt a,
#outer #main dl.meta dd,
#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag,
#outer #main dl.meta .tags a,
#outer #main dl.meta .tags a.tag,
#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
  font-size: 1em !important;
  font-weight: normal !important;
  color: #b5c9d1 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dt,
#outer #main dl.meta dt a {
  color: rgba(251, 201, 130, 0.72) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.62em !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  color: #fbc982 !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.55) !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"],
#outer #main dl.meta dd.rating a[href*="Mature"] {
  color: #e5ae69 !important;
}

#outer #main dl.meta dd.relationship,
#outer #main dl.meta dd.relationship a,
#outer #main dl.meta dd.relationship a.tag {
  text-transform: none !important;
  font-weight: normal !important;
  color: #e5edf0 !important;
}

#outer #main dl.meta dd.freeform,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag {
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.01em !important;
  color: rgba(181, 201, 209, 0.66) !important;
}

#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #d9808c !important;
  text-transform: none !important;
  font-weight: normal !important;
}

#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(181, 201, 209, 0.4) !important;
}

#outer #main dl.meta dd.warning a.tag[href*="Choose"] {
  color: #fbc982 !important;
}

#outer #main dl.meta dl.stats {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  line-height: 1.9 !important;
}

#outer #main dl.meta dl.stats dt {
  font-size: 0.62em !important;
}

#outer #main dl.meta dl.stats dd {
  color: #fbc982 !important;
  margin-right: 1.2em !important;
}

#outer #main dl.work.meta {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  width: 100% !important;
  max-width: 864px !important;
  margin: 1.6em auto 0 !important;
  padding: 38.4px 4% 30.4px !important;
  background-color: rgba(16, 43, 69, 0.4) !important;
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.62), rgba(5, 21, 34, 0.35)) !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.16) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
}

#outer #main dl.work.meta > dt {
  flex-grow: 0 !important;
  flex-shrink: 0 !important;
  flex-basis: 165px !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0.35em 1.8em 0.5em 0 !important;
  border: none !important;
  background: transparent !important;
  box-sizing: border-box !important;
  white-space: normal !important;
}

#outer #main dl.work.meta > dd {
  flex-grow: 1 !important;
  flex-shrink: 1 !important;
  flex-basis: 75% !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0.25em 0 0.5em 0 !important;
  border: none !important;
  background: transparent !important;
  box-sizing: border-box !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.work.meta > dd ul,
#outer #main dl.work.meta > dd li,
#outer #main dl.work.meta > dd a,
#outer #main dl.work.meta > dd a.tag,
#outer #main dl.work.meta > dd span,
#outer #main dl.work.meta > dd dl.stats,
#outer #main dl.work.meta > dd dl.stats dt,
#outer #main dl.work.meta > dd dl.stats dd {
  float: none !important;
  max-width: 100% !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.work.meta > dd ul {
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main dl.work.meta > dd ul li {
  display: inline !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd {
  max-width: 100% !important;
  overflow-wrap: break-word !important;
  word-break: normal !important;
}

#outer #main dl.meta > dd,
#outer #main dl.meta dd.stats,
#outer #main dl.meta dl.stats,
#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  text-align: left !important;
  text-indent: 0 !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta > dd dl.stats dt,
#outer #main dl.work.meta > dd dl.stats dd,
#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline-block !important;
  white-space: nowrap !important;
  overflow-wrap: normal !important;
  word-break: normal !important;
  vertical-align: baseline !important;
}

#workskin {
  width: 100%;
  max-width: 864px;
  margin: 0 auto 2.5em;
  padding: 22.4px 4% 57.6px;
  font-size: 1.2em;
  background-color: transparent;
  background-image: linear-gradient(to bottom, rgba(5, 21, 34, 0.35) 0%, rgba(4, 19, 31, 0.18) 26%, rgba(2, 17, 31, 0) 58%);
  border: none;
  border-radius: 0;
  box-shadow: none;
  box-sizing: border-box;
}

.userstuff {
  line-height: 2.05;
  color: #c9d8dd;
}

#workskin .userstuff {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
}

#outer #main #previewpane,
#outer #main .draft,
#outer #main div.draft.work,
#outer #main #work-skin,
#outer #main #previewpane .wrapper,
#outer #main #previewpane #workskin,
#outer #main #previewpane #chapters,
#outer #main #previewpane .chapter {
  background-color: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #c9d8dd !important;
}

#outer #main #previewpane {
  display: flow-root !important;
  position: relative !important;
  max-width: 864px !important;
  margin: 0 auto 2.6em !important;
  padding: 3.4em 3em 2.4em !important;
  box-sizing: border-box !important;
  background-color: #0b2138 !important;
  background-image: linear-gradient(to bottom, #0e2840, #071929) !important;
  box-shadow: 0 26px 50px -34px rgba(0, 0, 0, 1),
    inset 0 -70px 90px -70px rgba(251, 201, 130, 0.28) !important;
}

#outer #main #previewpane:before {
  content: "DRAFT PREVIEW";
  display: block;
  position: absolute;
  top: 1.5em;
  left: 0;
  right: 0;
  text-align: center;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 10px;
  letter-spacing: 0.34em;
  text-indent: 0.34em;
  text-transform: uppercase;
  color: rgba(251, 201, 130, 0.55);
}

#outer #main #previewpane h2,
#outer #main #previewpane h3,
#outer #main #previewpane h4,
#outer #main #previewpane .title,
#outer #main #previewpane .byline {
  text-shadow: none !important;
}

#outer #main #previewpane .userstuff,
#outer #main #previewpane .userstuff p {
  color: #c9d8dd !important;
}

#outer #main #previewpane .byline,
#outer #main #previewpane h3.byline {
  color: rgba(181, 201, 209, 0.62) !important;
}

#outer #main #previewpane .preface,
#outer #main #previewpane .preface.group {
  margin: 0 0 2.4em !important;
}

#outer #main #previewpane h3.byline,
#outer #main #previewpane .byline {
  margin: 0 0 2.2em !important;
}

#outer #main #previewpane #chapters,
#outer #main #previewpane .chapter {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #previewpane form,
#outer #main #previewpane fieldset,
#outer #main #previewpane .actions {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #previewpane ul.actions {
  text-align: center !important;
  margin: 2.8em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main #previewpane ul.actions li {
  display: inline-block !important;
  float: none !important;
  margin: 0 0.3em 0.55em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

.userstuff a,
.userstuff a:link,
.userstuff a:visited {
  color: #fbc982;
  text-decoration: none;
  border-bottom: none;
  padding-bottom: 3px;
  background: linear-gradient(to right, rgba(251, 201, 130, 0) 0%, rgba(251, 201, 130, 0.18) 34%, rgba(251, 201, 130, 0.55) 72%, rgba(251, 201, 130, 1) 100%);
  background-repeat: no-repeat;
  background-size: 100% 1px;
  background-position: 0 100%;
}

.userstuff a:hover,
.userstuff a:focus {
  color: #ffeecd;
  background: linear-gradient(to right, rgba(251, 201, 130, 0) 0%, rgba(251, 201, 130, 0.4) 30%, rgba(255, 240, 214, 1) 100%);
  background-repeat: no-repeat;
  background-size: 100% 2px;
  background-position: 0 100%;
}

.userstuff ul {
  list-style: none;
  padding-left: 1.9em;
  margin: 0.9em 0;
}

.userstuff ul > li {
  position: relative;
  margin: 0 0 0.55em;
}

.userstuff ul > li:before {
  content: "\2726";
  position: absolute;
  left: -1.6em;
  top: 0.06em;
  color: rgba(251, 201, 130, 0.72);
  font-size: 0.78em;
}

.userstuff ul ul > li:before {
  content: "\00B7";
  font-size: 1.4em;
  top: -0.28em;
  color: rgba(181, 201, 209, 0.55);
}

.userstuff ol {
  padding-left: 1.9em;
  margin: 0.9em 0;
}

.userstuff ol > li {
  margin: 0 0 0.55em;
}

.userstuff blockquote {
  background-color: rgba(16, 43, 69, 0.35);
  background-image: linear-gradient(to right, rgba(16, 43, 69, 0.6), rgba(16, 43, 69, 0));
  border: none;
  padding: 1.1em 1.7em;
  color: #c9d8dd;
  font-style: italic;
}

.userstuff hr {
  border: 0;
  height: 0;
  margin: 3em auto;
  text-align: center;
  overflow: visible;
}

.userstuff hr:after {
  content: "✦   ✦   ✦";
  display: block;
  color: rgba(251, 201, 130, 0.55);
  letter-spacing: 0.9em;
  text-indent: 0.9em;
  font-size: 0.72em;
  line-height: 0;
  text-shadow: 0 0 18px rgba(251, 201, 130, 0.5);
}

.chapter .title,
.preface .title {
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Didot LT STD", "Hoefler Text", Garamond, serif;
  font-weight: normal;
  text-align: center;
  font-size: 1.75em;
  line-height: 1.35;
  padding-bottom: 0.2em;
  color: #f4f7f8 !important;
  letter-spacing: 0.02em;
  text-shadow: 0 0 40px rgba(16, 43, 69, 0.95);
}

.chapter .title,
.chapter .title a,
.preface .title,
.preface .title a {
  background: none !important;
  background-clip: border-box !important;
  color: #f4f7f8 !important;
}

.chapter .title a:hover,
.preface .title a:hover {
  color: #fbc982 !important;
}

.chapter .title:after {
  content: "✦";
  display: block;
  margin: 0.5em auto 0;
  font-size: 0.52em;
  color: rgba(251, 201, 130, 0.6);
  text-shadow: 0 0 18px rgba(251, 201, 130, 0.55);
}

#workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#workskin div.userstuff > p:first-of-type:first-letter {
  float: left;
  margin: 0.06em 0.13em 0 0;
  padding: 0;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Didot LT STD", "Hoefler Text", Garamond, serif;
  font-size: 5.4em;
  line-height: 0.78;
  font-weight: normal;
  color: #fbc982;
  text-shadow: 0 0 30px rgba(251, 201, 130, 0.45), 0 0 60px rgba(16, 43, 69, 0.95);
}

#workskin .userstuff blockquote p:first-of-type:first-letter,
#workskin .userstuff li p:first-of-type:first-letter,
#outer #main .notes .userstuff p:first-of-type:first-letter,
#outer #main .summary .userstuff p:first-of-type:first-letter {
  float: none;
  margin: 0;
  padding: 0;
  font-family: inherit;
  font-size: inherit;
  line-height: inherit;
  color: inherit;
  text-shadow: none;
}

#workskin .userstuff p {
  margin-bottom: 1.15em;
}

#workskin .userstuff p:last-child {
  margin-bottom: 0;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: rgba(2, 17, 31, 0.75) !important;
  color: #8cbfa3 !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0.2em 0.45em !important;
}

#workskin .userstuff pre {
  padding: 1.1em 1.3em !important;
  overflow-x: auto !important;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent !important;
  color: #cfe0e6 !important;
  border-color: rgba(181, 201, 209, 0.16) !important;
}

#outer #main ul.chapter.actions {
  float: none !important;
  clear: both !important;
  display: flow-root !important;
  width: auto !important;
  text-align: center !important;
  margin: 0 0 2em 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 0.22em !important;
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
  background-color: rgba(16, 43, 69, 0.3) !important;
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.55), rgba(16, 43, 69, 0)) !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: 100% !important;
  max-width: 864px !important;
  margin: 1.7em auto !important;
  padding: 1.4em 1.8em 1.6em !important;
  box-sizing: border-box !important;
  color: #c9d8dd !important;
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
  margin: 0 0 0.6em 0 !important;
  padding: 0 !important;
  color: #fbc982 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  font-weight: normal !important;
  font-size: 0.62em !important;
  letter-spacing: 0.28em !important;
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
  color: #c9d8dd !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif !important;
  font-style: normal !important;
  line-height: 1.95 !important;
}

#outer #main .notes p + p,
#outer #main .preface .summary p + p {
  margin-top: 0.95em !important;
}

#outer #main .notes a,
#outer #main .notes a:link,
#outer #main .notes a:visited,
#outer #main .preface .summary a {
  color: #fbc982 !important;
  text-decoration: none !important;
  border-bottom: 1px solid rgba(251, 201, 130, 0.35) !important;
}

#outer #main .chapter,
#outer #main .chapter .preface,
#outer #main .preface,
#outer #main .preface .module,
#outer #main .afterword,
#outer #main .afterword .module,
#outer #main #workskin .heading,
#outer #main #workskin .module {
  border-color: rgba(181, 201, 209, 0.14) !important;
}

#outer #main .kudos,
#outer #main p.kudos,
#outer #main .kudos p {
  background: radial-gradient(circle 2.3px at 171px 139px, rgba(181,201,209,0.35) 0.9px, transparent 1.4px),
    radial-gradient(circle 3.0px at 48px 31px, rgba(251,201,130,0.35) 1.6px, transparent 2.1px),
    radial-gradient(circle 2.6px at 147px 77px, rgba(251,201,130,0.35) 1.2px, transparent 1.7px),
    radial-gradient(circle 2.6px at 195px 79px, rgba(251,201,130,0.75) 1.2px, transparent 1.7px),
    radial-gradient(circle 2.6px at 287px 61px, rgba(181,201,209,0.45) 1.2px, transparent 1.7px),
    radial-gradient(circle 3.0px at 60px 36px, rgba(251,201,130,0.45) 1.6px, transparent 2.1px),
    radial-gradient(circle 2.1px at 174px 42px, rgba(251,201,130,0.75) 0.7px, transparent 1.2px),
    radial-gradient(circle 2.1px at 91px 121px, rgba(251,201,130,0.35) 0.7px, transparent 1.2px),
    radial-gradient(circle 2.1px at 219px 106px, rgba(181,201,209,0.45) 0.7px, transparent 1.2px),
    radial-gradient(circle 2.3px at 121px 9px, rgba(251,201,130,0.35) 0.9px, transparent 1.4px),
    radial-gradient(circle 2.1px at 281px 119px, rgba(251,201,130,0.6) 0.7px, transparent 1.2px),
    linear-gradient(to bottom, rgba(13,37,60,0.55), rgba(13,37,60,0.55)) !important;
  background-repeat: repeat !important;
  background-size: 300px 150px !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2.2em auto !important;
  max-width: 864px !important;
  padding: 1.4em 1.6em !important;
  color: rgba(181, 201, 209, 0.72) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.92em !important;
  line-height: 2.1 !important;
  text-align: center !important;
}

#outer #main .kudos p {
  background-color: transparent !important;
  background-image: none !important;
  background-repeat: repeat !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .kudos:before,
#outer #main p.kudos:before {
  content: "THOSE WHO LEFT LIGHT" !important;
  display: block !important;
  margin-bottom: 1em !important;
  color: #fbc982 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.32em !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
  text-shadow: 0 0 20px rgba(251, 201, 130, 0.4) !important;
}

#outer #main .kudos a,
#outer #main .kudos a:link,
#outer #main .kudos a:visited {
  color: rgba(181, 201, 209, 0.72) !important;
  text-decoration: none !important;
  border: none !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
}

#outer #main .kudos a:hover,
#outer #main .kudos a:focus {
  color: #fbc982 !important;
  background: transparent !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.55) !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  max-width: none !important;
  text-align: inherit !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  font-size: 0.62em !important;
  line-height: 1.9 !important;
}

#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats dd.kudos,
#outer #main dl.stats dd.kudos a,
#outer #main .stats .kudos a {
  color: #fbc982 !important;
  font-size: 0.72em !important;
}

#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  margin: 2.2em auto !important;
  padding: 1.4em 1.6em !important;
  font-size: 1em !important;
}

#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "THOSE WHO LEFT LIGHT" !important;
  display: block !important;
  font-size: 0.62em !important;
}

#outer #main #feedback,
#outer #main .feedback {
  width: 100% !important;
  max-width: 864px !important;
  margin-left: auto !important;
  margin-right: auto !important;
  box-sizing: border-box !important;
}

#outer #main .feedback .actions {
  text-align: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main ol.comment.index li.comment,
#outer #main .index li.comment,
#outer #main .inbox li.comment,
#outer #main li.comment:nth-of-type(odd),
#outer #main li.comment:nth-of-type(even),
#outer #main li.comment {
  display: block;
  background-color: rgba(16, 43, 69, 0.28) !important;
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.5), rgba(16, 43, 69, 0)) !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.12) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 25.6px 27.2px !important;
  margin: 0 0 41.6px 0 !important;
  overflow: hidden !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  overflow: hidden !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #fbc982 !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  font-size: 1.18em !important;
  padding: 0 !important;
  margin: 0 0 14.4px 0 !important;
  text-shadow: 0 0 22px rgba(251, 201, 130, 0.28) !important;
}

#outer #main li.comment .byline a {
  color: #fbc982 !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  margin-top: 5.6px !important;
  color: rgba(181, 201, 209, 0.34) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.6em !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 17.6px 8px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55) !important;
  border-radius: 50% !important;
  overflow: visible !important;
}

#outer #main li.comment p.icon:before,
#outer #main div.comment p.icon:before,
#outer #main .inbox p.icon:before {
  border-top: 1px solid rgba(251, 201, 130, 0.42) !important;
  z-index: -1 !important;
}

#outer #main li.comment p.icon:after,
#outer #main div.comment p.icon:after,
#outer #main .inbox p.icon:after {
  border-bottom: 1px solid rgba(251, 201, 130, 0.42) !important;
  z-index: 2 !important;
}

#outer #main li.comment p.icon:before,
#outer #main li.comment p.icon:after,
#outer #main div.comment p.icon:before,
#outer #main div.comment p.icon:after,
#outer #main .inbox p.icon:before,
#outer #main .inbox p.icon:after {
  width: 78px !important;
  height: 28px !important;
  margin: -14.0px 0 0 -39.0px !important;
}

#outer #main li.comment.guest p.icon:before,
#outer #main div.comment.guest p.icon:before {
  z-index: 2 !important;
  border-top-color: rgba(251, 201, 130, 0.15) !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 56px !important;
  height: 56px !important;
  border: none !important;
  border-radius: 50% !important;
  overflow: hidden !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-style: normal !important;
  color: #c9d8dd !important;
  font-size: 0.98em !important;
  line-height: 1.9 !important;
}

#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  margin: 19.2px 0 0 0 !important;
  padding: 0 !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: hidden !important;
}

#outer #main .thread,
#outer #main .thread .even,
#outer #main .thread .odd,
#outer #main ul.thread li {
  background: transparent !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  display: inline-block !important;
  background-color: #001321 !important;
  background-image: none !important;
  border: 1px solid rgba(181, 201, 209, 0.25) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: rgba(181, 201, 209, 0.45) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.64em !important;
  padding: 0.72em 1.5em !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied {
  color: #fbc982 !important;
  background-color: #001321 !important;
  background-image: linear-gradient(to bottom, #04203a, #001321) !important;
  border: 1px solid rgba(251, 201, 130, 0.45) !important;
}

#outer #main .comment .actions label,
#outer #main li.comment .actions label {
  cursor: pointer !important;
  display: inline-block !important;
  line-height: 1.25 !important;
}

#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main #inbox-filters label {
  color: #cfe0e6 !important;
  cursor: pointer !important;
}

#outer #main ol.comment.index,
#outer #main ul.comment.index,
#outer #main ol.comment,
#outer #main .comment.index,
#outer #main .inbox ol.comment,
#outer #main .inbox .comment.index,
#outer #main fieldset.comments,
#outer #main form.inbox fieldset {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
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
  background-color: rgba(16, 43, 69, 0.22) !important;
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.42), rgba(16, 43, 69, 0)) !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .dynamic p,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: rgba(181, 201, 209, 0.72) !important;
}

#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  background-color: rgba(0, 19, 33, 0.9) !important;
  color: #cfe0e6 !important;
  border: 1px solid rgba(181, 201, 209, 0.3) !important;
  border-radius: 0 !important;
}

input,
textarea,
select {
  background-color: rgba(0, 19, 33, 0.85);
  color: #cfe0e6;
  border: 1px solid rgba(181, 201, 209, 0.3);
  border-radius: 0;
  box-shadow: none;
}

input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background-color: rgba(0, 19, 33, 0.95) !important;
  background-image: none !important;
  color: #f4f7f8 !important;
  border-color: #fbc982 !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.4), 0 0 22px -6px rgba(251, 201, 130, 0.5) !important;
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
  border: none !important;
  box-shadow: none !important;
  color: #cfe0e6 !important;
}

#outer #main form dt,
#outer #main form dt label,
#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main form .required,
#outer #main .post dt {
  color: rgba(251, 201, 130, 0.78) !important;
}

#outer #main form .heading,
#outer #main form h3,
#outer #main form h4,
#outer #main .post .heading {
  background: transparent !important;
  background-image: none !important;
  color: #fbc982 !important;
  border: none !important;
  box-shadow: none !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  text-shadow: 0 0 22px rgba(251, 201, 130, 0.28) !important;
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
  background-color: rgba(0, 19, 33, 0.85) !important;
  background-image: none !important;
  color: #cfe0e6 !important;
  border: 1px solid rgba(181, 201, 209, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main select option {
  background: #0a2137;
  color: #cfe0e6;
}

#outer #main .navigation select {
  background-color: rgba(0, 19, 33, 0.85) !important;
  background-image: none !important;
  color: #cfe0e6 !important;
  border: 1px solid rgba(181, 201, 209, 0.3) !important;
  border-radius: 0 !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 1em !important;
  padding: 0.4em 0.5em !important;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  background-color: rgba(0, 19, 33, 0.85) !important;
  background-image: none !important;
  color: #cfe0e6 !important;
  border: 1px solid rgba(181, 201, 209, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.55em 0.7em !important;
  max-width: 100% !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.92em !important;
  cursor: pointer !important;
}

#outer input[type="file"]::file-selector-button {
  appearance: none;
  background-color: #001321;
  background-image: linear-gradient(to bottom, #04203a, #001321);
  border: 1px solid rgba(251, 201, 130, 0.45);
  border-radius: 0;
  box-shadow: none;
  color: #fbc982;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.24em;
  font-size: 0.72em;
  font-weight: normal;
  padding: 0.7em 1.4em;
  margin: 0 1.2em 0 0;
  cursor: pointer;
}

#outer input[type="file"]::file-selector-button:hover {
  background: #fbc982;
  background-image: none;
  color: #02111f;
}

#outer input[type="file"]::-webkit-file-upload-button {
  appearance: none;
  background-color: #001321;
  background-image: linear-gradient(to bottom, #04203a, #001321);
  border: 1px solid rgba(251, 201, 130, 0.45);
  border-radius: 0;
  box-shadow: none;
  color: #fbc982;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.24em;
  font-size: 0.72em;
  font-weight: normal;
  padding: 0.7em 1.4em;
  margin: 0 1.2em 0 0;
  cursor: pointer;
}

#outer input[type="file"]::-webkit-file-upload-button:hover {
  background: #fbc982;
  background-image: none;
  color: #02111f;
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
#outer #main .filters input[type="checkbox"],
#outer #main .filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  position: relative !important;
  top: auto !important;
  left: auto !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 14px !important;
  height: 14px !important;
  min-width: 14px !important;
  min-height: 14px !important;
  max-width: 14px !important;
  max-height: 14px !important;
  margin: 0 0.6em 0 0 !important;
  padding: 0 !important;
  border: 1px solid rgba(251, 201, 130, 0.75) !important;
  border-radius: 0 !important;
  background: rgba(2, 17, 31, 0.7) !important;
  background-image: none !important;
  box-shadow: none !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: middle !important;
  line-height: 1 !important;
  cursor: pointer !important;
}

#outer #main input[type="radio"],
#outer #main .filters input[type="radio"],
#outer #main #inbox-filters input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked,
#outer #main .filters input[type="checkbox"]:checked,
#outer #main .filters input[type="radio"]:checked,
#outer #main #inbox-filters input[type="radio"]:checked {
  background: #fbc982 !important;
  background-image: none !important;
  border-color: #fbc982 !important;
  box-shadow: 0 0 14px rgba(251, 201, 130, 0.65) !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0px !important;
  left: 4px !important;
  width: 3px !important;
  height: 7px !important;
  border: solid #02111f !important;
  border-width: 0 2px 2px 0 !important;
  border-radius: 0 !important;
  transform: rotate(45deg) !important;
}

#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked {
  background: #d9808c !important;
  border-color: #d9808c !important;
  box-shadow: 0 0 14px rgba(217, 128, 140, 0.55) !important;
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main .actions input[type="checkbox"],
#outer #main .actions input[type="radio"],
#outer #main .actions label input[type="checkbox"],
#outer #main li.comment input[type="checkbox"] {
  width: 14px !important;
  height: 14px !important;
  min-width: 14px !important;
  min-height: 14px !important;
  max-width: 14px !important;
  max-height: 14px !important;
  padding: 0 !important;
  border-width: 1px !important;
  border-style: solid !important;
  border-color: rgba(251, 201, 130, 0.75) !important;
  line-height: 1 !important;
  vertical-align: middle !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main fieldset label,
#outer #main form label {
  color: #cfe0e6 !important;
  cursor: pointer !important;
}

#outer #main.stats-index dl.statistics {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 48px 0 0 0 !important;
  padding: 25.6px 41.6px 30.4px !important;
  background-color: rgba(16, 43, 69, 0.4) !important;
  background-image: linear-gradient(to bottom, rgba(16, 43, 69, 0.62), rgba(5, 21, 34, 0.3)) !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.16) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
  overflow: visible !important;
  font-size: 1em !important;
}

#outer #main.stats-index dl.statistics dt {
  display: flex !important;
  align-items: center !important;
  flex-grow: 1 !important;
  flex-shrink: 1 !important;
  flex-basis: 60% !important;
  float: none !important;
  clear: none !important;
  overflow: visible !important;
  width: auto !important;
  margin: 0 !important;
  padding: 18px 2em 18px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
  color: rgba(181, 201, 209, 0.5) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  line-height: 1 !important;
}

#outer #main.stats-index dl.statistics dd {
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  flex-grow: 1 !important;
  flex-shrink: 1 !important;
  flex-basis: 30% !important;
  float: none !important;
  clear: none !important;
  overflow: visible !important;
  width: auto !important;
  margin: 0 !important;
  padding: 18px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
  text-align: right !important;
  color: #fbc982 !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-size: 1.95em !important;
  line-height: 1 !important;
  text-shadow: 0 0 28px rgba(251, 201, 130, 0.3) !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
  box-shadow: none !important;
  padding: 19.2px 0 !important;
  margin: 0 !important;
  width: 100% !important;
  box-sizing: border-box !important;
  text-align: left !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 1em !important;
  color: rgba(181, 201, 209, 0.72) !important;
  line-height: 1.8 !important;
}

#outer #main.stats-index .index li a {
  color: rgba(181, 201, 209, 0.72) !important;
  text-decoration: none !important;
}

#outer #main.stats-index .index li a:hover {
  background: transparent !important;
  color: #fbc982 !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.55) !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  font-size: 26px !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
  color: #f4f7f8 !important;
  border: none !important;
  border-bottom: 1px solid rgba(251, 201, 130, 0.22) !important;
  padding-bottom: 0.35em !important;
  margin: 41.6px 0 8px 0 !important;
  text-shadow: 0 0 34px rgba(16, 43, 69, 0.95) !important;
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: both !important;
  display: block !important;
  width: 100% !important;
  margin: 8px 0 0 0 !important;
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
  font-weight: normal !important;
}

#outer #main.stats-index dl.stats,
#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
  font-size: 1.02em !important;
  color: rgba(181, 201, 209, 0.5) !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd a,
#outer #main.stats-index .index dl.stats dd {
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  font-size: 1.02em !important;
  color: #fbc982 !important;
}

#outer #main.stats-index .kudos:before,
#outer #main.stats-index dt.kudos:before,
#outer #main.stats-index dd.kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index .kudos,
#outer #main dl.statistics .kudos {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding-left: 0 !important;
  max-width: none !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  width: auto !important;
  min-height: 66px !important;
  padding-left: 88px !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  overflow: visible !important;
  margin: 0 !important;
  padding: 0 !important;
  border-radius: 50% !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.4),
    0 0 30px -6px rgba(251, 201, 130, 0.5) !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  max-width: 64px !important;
  max-height: 64px !important;
  border: none !important;
  border-radius: 50% !important;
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
  text-align: left !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.collection.blurb .header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 48px !important;
  height: 48px !important;
  border-radius: 50% !important;
  overflow: visible !important;
  background: transparent !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.4), 0 0 22px -6px rgba(251, 201, 130, 0.5) !important;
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
  border-radius: 50% !important;
  overflow: hidden !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading,
#outer #main li.collection.blurb .header h4.heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
  text-align: left !important;
}

#outer #main li.user.blurb h4.heading,
#outer #main li.pseud.blurb h4.heading,
#outer #main li.collection.blurb h4.heading,
#outer #main li.user.blurb h5.heading,
#outer #main li.pseud.blurb h5.heading,
#outer #main li.collection.blurb h5.heading {
  text-align: left !important;
}

#outer #main li.user.blurb h4.heading a:first-of-type,
#outer #main li.pseud.blurb h4.heading a:first-of-type,
#outer #main li.collection.blurb h4.heading a:first-of-type {
  display: block !important;
  margin: 0 0 6px 0 !important;
  font-size: 24px !important;
  text-align: left !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  max-width: 100% !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module,
#outer #main.bookmarks-index li.user.short.blurb .header.module {
  position: relative !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  padding-right: 6.5em !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime {
  position: absolute !important;
  top: 0.3em !important;
  right: 0.5em !important;
  left: auto !important;
  white-space: nowrap !important;
  text-align: right !important;
}

#outer #main .bookmark p.status {
  background: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  margin-top: 0.5em !important;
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
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  display: inline !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 10px !important;
  line-height: 1.4 !important;
  color: rgba(181, 201, 209, 0.4) !important;
}

#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #fbc982 !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(181, 201, 209, 0.12) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.4em 0 0 0 !important;
  padding: 1.4em 0 0 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  color: #c8d8dd !important;
  font-style: italic !important;
  text-align: center !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  width: 100% !important;
  margin: 32px 0 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.3) !important;
  box-sizing: border-box !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  display: flex !important;
  align-items: center !important;
  flex-grow: 1 !important;
  flex-shrink: 1 !important;
  flex-basis: 70% !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1.1em 1.5em 1.1em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
  color: rgba(181, 201, 209, 0.45) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.4 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  flex-grow: 0 !important;
  flex-shrink: 1 !important;
  flex-basis: 25% !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1.1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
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
#outer #main.subscriptions-index fieldset {
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #cfe0e6 !important;
  text-decoration: none !important;
  border: none !important;
  font-size: 1.15em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a:hover {
  color: #fbc982 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(181, 201, 209, 0.45) !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.56em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate h2.heading {
  display: block !important;
  margin: 0.8em 0 0 !important;
  padding-bottom: 0.8em !important;
  border: none !important;
  border-bottom: 1px solid rgba(251, 201, 130, 0.3) !important;
}

#outer #main.works-navigate h2.heading:after {
  content: none !important;
}

#outer #main.works-navigate h2.heading a {
  color: #f4f7f8 !important;
  text-decoration: none !important;
}

#outer #main.works-navigate h2.heading a:hover {
  color: #fbc982 !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  position: relative !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0 0 0 34px !important;
  border: none !important;
  background: linear-gradient(to bottom, rgba(251, 201, 130, 0) 0%, rgba(251, 201, 130, 0.3) 4%, rgba(251, 201, 130, 0.3) 96%, rgba(251, 201, 130, 0) 100%) !important;
  background-repeat: no-repeat !important;
  background-size: 1px 100% !important;
  background-position: 9px 0 !important;
  box-shadow: none !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  position: relative !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.08) !important;
  margin: 0 !important;
  padding: 1em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li:before {
  content: "" !important;
  position: absolute !important;
  left: -29px !important;
  top: 1.55em !important;
  width: 7px !important;
  height: 7px !important;
  border-radius: 50% !important;
  background: rgba(181, 201, 209, 0.45) !important;
  box-shadow: 0 0 0 3px #011019 !important;
}

#outer #main.works-navigate ol.chapter.index li:hover:before {
  background: rgba(251, 201, 130, 0.8) !important;
}

#outer #main.works-navigate ol.chapter.index li.current:before,
#outer #main.works-navigate ol.chapter.index li.selected:before {
  left: -31px !important;
  top: 1.4em !important;
  width: 11px !important;
  height: 11px !important;
  background: #fbc982 !important;
  box-shadow: 0 0 0 3px #011019, 0 0 18px rgba(251, 201, 130, 0.9) !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #cfe0e6 !important;
  text-decoration: none !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 1.05em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #fbc982 !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.55) !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: rgba(181, 201, 209, 0.34) !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.6em !important;
}

#outer #main .icon:not(img) {
  position: relative;
  overflow: visible !important;
  z-index: 0 !important;
}

#outer #main .icon:not(img):before,
#outer #main .icon:not(img):after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 50% !important;
  left: 50% !important;
  width: 140% !important;
  height: 50% !important;
  margin: -25% 0 0 -70% !important;
  border: none !important;
  border-radius: 50% !important;
  transform: rotate(-24deg) !important;
}

#outer #main .icon:not(img):before {
  border-top: 1px solid rgba(251, 201, 130, 0.42) !important;
  z-index: -1 !important;
}

#outer #main .icon:not(img):after {
  border-bottom: 1px solid rgba(251, 201, 130, 0.42) !important;
  z-index: 2 !important;
}

#outer #main .guest .icon:not(img):before,
#outer #main li.comment.guest .icon:not(img):before {
  z-index: 2 !important;
  border-top-color: rgba(251, 201, 130, 0.15) !important;
}

#outer #main img.icon {
  border-radius: 50% !important;
  overflow: hidden !important;
}

#outer #main .skins .icon:before,
#outer #main .skins .icon:after,
#outer #main li.skin .icon:before,
#outer #main li.skin .icon:after,
#outer #main .skins img.icon,
#outer #main li.skin img.icon {
  content: none !important;
  border-radius: 0 !important;
}

#outer #main li.pseud.blurb > .icon,
#outer #main li.user.pseud.blurb > .icon,
#outer #main li.picture.blurb > .icon {
  float: left !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 22px 10px 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55) !important;
}

#outer #main li.pseud.blurb > .icon img,
#outer #main li.user.pseud.blurb > .icon img,
#outer #main li.picture.blurb > .icon img {
  display: block !important;
  width: 56px !important;
  height: 56px !important;
  max-width: 56px !important;
  max-height: 56px !important;
  border: none !important;
}

#outer #main li.pseud.blurb h4.heading,
#outer #main li.pseud.blurb h5.heading,
#outer #main li.picture.blurb h4.heading,
#outer #main li.picture.blurb h5.heading {
  text-align: left !important;
}

#outer #main li.pseud.blurb h4.heading a:first-of-type,
#outer #main li.picture.blurb h4.heading a:first-of-type {
  display: block !important;
  margin: 0 0 6px 0 !important;
  font-size: 24px !important;
  text-align: left !important;
}

#outer #main .icon:not(img) {
  width: 48px;
  height: 48px;
}

#outer #main .icon:not(img) > a,
#outer #main .icon:not(img) > a > img {
  display: block;
  max-width: 100%;
  max-height: 100%;
}

#outer #main .icon:not(img) > a {
  position: relative !important;
  display: block !important;
  width: 100% !important;
  height: 100% !important;
}

#outer #main .icon:not(img) > a:before,
#outer #main .icon:not(img) > a:after {
  content: none;
}

#outer #main li:nth-of-type(11n+1) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+1) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+1) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+1) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 16.68% !important;
  top: 85.8% !important;
  width: 9% !important;
  height: 9% !important;
  margin: -4.5% 0 0 -4.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+2) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+2) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+2) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+2) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 113.96% !important;
  top: 29.98% !important;
  width: 12% !important;
  height: 12% !important;
  margin: -6.0% 0 0 -6.0% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
  box-shadow: 0 0 18px rgba(251, 201, 130, 0.85), 0 0 38px rgba(251, 201, 130, 0.4) !important;
}

#outer #main li:nth-of-type(11n+2) > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+2) > .header > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+2) > .module > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+2) > .header.module > .icon:not(img) > a:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -12.25% !important;
  top: 66.15% !important;
  width: 7% !important;
  height: 7% !important;
  margin: -3.5% 0 0 -3.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+3) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+3) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+3) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+3) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 84.76% !important;
  top: 14.03% !important;
  width: 8.5% !important;
  height: 8.5% !important;
  margin: -4.25% 0 0 -4.25% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: -1 !important;
}

#outer #main li:nth-of-type(11n+4) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+4) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+4) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+4) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 54.56% !important;
  top: 75.23% !important;
  width: 8% !important;
  height: 8% !important;
  margin: -4.0% 0 0 -4.0% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+5) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+5) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+5) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+5) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -13.95% !important;
  top: 78.47% !important;
  width: 10% !important;
  height: 10% !important;
  margin: -5.0% 0 0 -5.0% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+5) > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+5) > .header > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+5) > .module > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+5) > .header.module > .icon:not(img) > a:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 105.52% !important;
  top: 42.87% !important;
  width: 6.5% !important;
  height: 6.5% !important;
  margin: -3.25% 0 0 -3.25% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+6) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+6) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+6) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+6) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0.01% !important;
  top: 51.76% !important;
  width: 9% !important;
  height: 9% !important;
  margin: -4.5% 0 0 -4.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: -1 !important;
}

#outer #main li:nth-of-type(11n+7) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+7) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+7) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+7) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 90.78% !important;
  top: 55.54% !important;
  width: 7.5% !important;
  height: 7.5% !important;
  margin: -3.75% 0 0 -3.75% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+8) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+8) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+8) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+8) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 113.95% !important;
  top: 21.53% !important;
  width: 11% !important;
  height: 11% !important;
  margin: -5.5% 0 0 -5.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
  box-shadow: 0 0 16px rgba(251, 201, 130, 0.85), 0 0 35px rgba(251, 201, 130, 0.4) !important;
}

#outer #main li:nth-of-type(11n+8) > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+8) > .header > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+8) > .module > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+8) > .header.module > .icon:not(img) > a:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -6.61% !important;
  top: 84.57% !important;
  width: 7% !important;
  height: 7% !important;
  margin: -3.5% 0 0 -3.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+9) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+9) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+9) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+9) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 15.24% !important;
  top: 85.97% !important;
  width: 10% !important;
  height: 10% !important;
  margin: -5.0% 0 0 -5.0% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+10) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+10) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+10) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+10) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 109.14% !important;
  top: 16.59% !important;
  width: 7% !important;
  height: 7% !important;
  margin: -3.5% 0 0 -3.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: -1 !important;
}

#outer #main li:nth-of-type(11n+10) > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+10) > .header > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+10) > .module > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+10) > .header.module > .icon:not(img) > a:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 37.68% !important;
  top: 81.2% !important;
  width: 8.5% !important;
  height: 8.5% !important;
  margin: -4.25% 0 0 -4.25% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+11) > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+11) > .header > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+11) > .module > .icon:not(img) > a:before,
#outer #main li:nth-of-type(11n+11) > .header.module > .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -13.57% !important;
  top: 68.94% !important;
  width: 8% !important;
  height: 8% !important;
  margin: -4.0% 0 0 -4.0% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
}

#outer #main li:nth-of-type(11n+11) > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+11) > .header > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+11) > .module > .icon:not(img) > a:after,
#outer #main li:nth-of-type(11n+11) > .header.module > .icon:not(img) > a:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 99.99% !important;
  top: 48.24% !important;
  width: 7% !important;
  height: 7% !important;
  margin: -3.5% 0 0 -3.5% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: -1 !important;
}

#outer #main .primary.header .icon:not(img) > a:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 113.96% !important;
  top: 29.98% !important;
  width: 12% !important;
  height: 12% !important;
  margin: -6.0% 0 0 -6.0% !important;
  border-radius: 50% !important;
  background: rgba(251, 201, 130, 1) !important;
  z-index: 3 !important;
  box-shadow: 0 0 18px rgba(251, 201, 130, 0.85), 0 0 38px rgba(251, 201, 130, 0.4) !important;
}

#outer #main li.guest:nth-of-type(11n+1) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+1) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    35.8px -11.2px 0 -24.6px rgba(251, 201, 130, 1),
    35.8px -11.2px 11px -23.6px rgba(251, 201, 130, 0.5) !important;
}

#outer #main li.guest:nth-of-type(11n+2) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+2) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    35.8px -15.9px 0 -25.5px rgba(251, 201, 130, 1),
    -35.8px 15.9px 0 -26.0px rgba(251, 201, 130, 0.85) !important;
}

#outer #main li.guest:nth-of-type(11n+3) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+3) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    -35.6px 10.6px 0 -25.5px rgba(251, 201, 130, 1) !important;
}

#outer #main li.guest:nth-of-type(11n+4) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+4) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    -31.7px 19.4px 0 -25.8px rgba(251, 201, 130, 1) !important;
}

#outer #main li.guest:nth-of-type(11n+5) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+5) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    34.9px -9.0px 0 -26.0px rgba(251, 201, 130, 1),
    -36.1px 12.1px 0 -25.5px rgba(251, 201, 130, 0.85) !important;
}

#outer #main li.guest:nth-of-type(11n+6) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+6) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    31.7px -19.4px 0 -25.9px rgba(251, 201, 130, 1) !important;
}

#outer #main li.guest:nth-of-type(11n+7) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+7) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    -35.8px 15.9px 0 -25.2px rgba(251, 201, 130, 1) !important;
}

#outer #main li.guest:nth-of-type(11n+8) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+8) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    36.3px -13.5px 0 -26.2px rgba(251, 201, 130, 1),
    -34.3px 17.9px 0 -25.8px rgba(251, 201, 130, 0.85) !important;
}

#outer #main li.guest:nth-of-type(11n+9) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+9) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    33.1px -18.7px 0 -25.5px rgba(251, 201, 130, 1) !important;
}

#outer #main li.guest:nth-of-type(11n+10) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+10) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    -32.6px 5.7px 0 -25.9px rgba(251, 201, 130, 1),
    32.6px -5.7px 0 -25.8px rgba(251, 201, 130, 0.9) !important;
}

#outer #main li.guest:nth-of-type(11n+11) > .icon:not(img),
#outer #main li.comment.guest:nth-of-type(11n+11) > .icon:not(img) {
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.35),
    0 0 26px -6px rgba(251, 201, 130, 0.55),
    31.1px -4.0px 0 -25.8px rgba(251, 201, 130, 1) !important;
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
#outer #main.home .favorite ul,
#outer #main.home .favorite li,
#outer #main.home .favorite li a {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite li a:focus,
#outer #main.home .favorite li a:hover,
#outer #main.home .favorite li a:focus {
  background: transparent !important;
  color: #fbc982 !important;
  text-decoration: none !important;
  text-shadow: 0 0 18px rgba(251, 201, 130, 0.6) !important;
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
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: #fbc982 !important;
  border-top: none !important;
  border-bottom: none !important;
  text-shadow: 0 0 24px rgba(251, 201, 130, 0.28) !important;
}

#outer #main.home .browse p {
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.98em !important;
  line-height: 1.95 !important;
  color: rgba(181, 201, 209, 0.5) !important;
  max-width: 36em !important;
  margin: 0 0 2.6em 0 !important;
}

#outer #main.home .browse ul {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.28) !important;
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
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
}

#outer #main.home .browse li a,
#outer #main .browse .index a,
#outer #main ul.menu a,
#outer #main.home ul li a {
  display: block !important;
  position: relative !important;
  padding: 1.15em 0 !important;
  background: none !important;
  color: #cfe0e6 !important;
  text-decoration: none !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-size: 23px !important;
  font-weight: normal !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:hover,
#outer #main.home .browse li a:focus {
  background: none !important;
  color: #fbc982 !important;
  text-decoration: none !important;
  text-shadow: 0 0 26px rgba(251, 201, 130, 0.5) !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main ul.news,
#outer #main .admin-banner,
#outer #main .social,
#outer #main .follow,
#outer #main.home .social,
#outer #main.home .follow {
  display: none !important;
}

th,
thead td {
  background: transparent;
  color: #fbc982;
  border: none;
  border-bottom: 1px solid rgba(251, 201, 130, 0.35);
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.64em;
  font-weight: normal;
}

td {
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(181, 201, 209, 0.08);
  color: #cfe0e6;
}

.listbox {
  background: transparent;
  border: none;
  border-radius: 0;
  box-shadow: none;
}

.listbox .heading {
  color: #fbc982;
}

.listbox .index {
  background: transparent;
  box-shadow: none;
}

#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main .listbox {
  border: none !important;
  background: transparent !important;
  background-image: none !important;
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
  color: #fbc982 !important;
  border: none !important;
  border-bottom: 1px solid rgba(251, 201, 130, 0.28) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: 0 0 24px rgba(251, 201, 130, 0.28) !important;
  font-family: "Bodoni MT", "Bodoni 72", Didot, "Hoefler Text", Garamond, serif !important;
  font-weight: normal !important;
}

#outer #main .listbox .heading a,
#outer #main .listbox > .heading a,
#outer #main .listbox h3.heading a,
#outer #main ul.media .heading a {
  background: transparent !important;
  color: #fbc982 !important;
  text-decoration: none !important;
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
  color: rgba(181, 201, 209, 0.5);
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
#outer #main .userstuff .notes {
  background-color: rgba(251, 201, 130, 0.07) !important;
  background-image: linear-gradient(to right, rgba(251, 201, 130, 0.14), rgba(251, 201, 130, 0)) !important;
  color: #cfe0e6 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  padding: 1em 1.4em !important;
}

#outer #main .notice li,
#outer #main .notice p,
#outer #main .notes li,
#outer #main .notes p,
#outer #main .footnote li,
#outer #main .footnote p {
  background: transparent !important;
  color: #cfe0e6 !important;
}

#outer #main .notice a,
#outer #main .footnote a {
  color: #fbc982 !important;
}

#outer .caution,
#outer #main .caution,
#outer #main .flash.caution {
  background-color: rgba(229, 174, 105, 0.09) !important;
  background-image: linear-gradient(to right, rgba(229, 174, 105, 0.18), rgba(229, 174, 105, 0)) !important;
  color: #cfe0e6 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1em 1.4em !important;
}

#outer .error,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .flash.error,
#outer #main .flash.alert {
  background-color: rgba(217, 128, 140, 0.1) !important;
  background-image: linear-gradient(to right, rgba(217, 128, 140, 0.2), rgba(217, 128, 140, 0)) !important;
  color: #f2c8ce !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1em 1.4em !important;
  font-weight: normal !important;
}

#modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content {
  background: #0a2137 !important;
  background-image: linear-gradient(to bottom, #102c47, #061a2c) !important;
  color: #cfe0e6 !important;
  border: none !important;
  border-top: 1px solid rgba(251, 201, 130, 0.35) !important;
  border-radius: 0 !important;
  box-shadow: 0 30px 90px -20px rgba(0, 0, 0, 0.95) !important;
}

#outer #tos_prompt a {
  color: #fbc982 !important;
  text-decoration: none !important;
  border-bottom: 1px solid rgba(251, 201, 130, 0.4) !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message {
  display: none !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  background-color: rgba(217, 128, 140, 0.1) !important;
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0.5em 0 0 0 !important;
  padding: 0.55em 1em !important;
  background-image: linear-gradient(to right, rgba(217, 128, 140, 0.2), rgba(217, 128, 140, 0)) !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #f2c8ce !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.85em !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.01em !important;
  line-height: 1.6 !important;
  text-align: left !important;
  text-transform: none !important;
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
  border-color: #d9808c !important;
  box-shadow: none !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #0a2137 !important;
  background-image: none !important;
  border-color: rgba(181, 201, 209, 0.14) !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #cfe0e6 !important;
  background: transparent !important;
  border: none !important;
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

#outer #main form dd.icon,
#outer #main form p.icon {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main form dd.icon img,
#outer #main form p.icon img {
  border: none !important;
  border-radius: 50% !important;
  box-shadow: 0 0 0 1px rgba(251, 201, 130, 0.4), 0 0 26px -6px rgba(251, 201, 130, 0.5) !important;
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

#outer #main .narrow-shown,
#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  text-align: center !important;
}

#outer #main .narrow-shown a,
#outer #main .narrow-shown > a,
#outer #main p.narrow-shown a,
#outer #main .narrow-shown a.action,
#outer #main .narrow-shown a#go_to_filters,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  display: inline-block !important;
  visibility: visible !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  overflow: visible !important;
  clip: auto !important;
  appearance: none !important;
  border: 1px solid rgba(251, 201, 130, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  line-height: 1.25 !important;
  padding: 0.72em 1.5em !important;
  margin: 0.6em auto !important;
  text-decoration: none !important;
}

#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover,
#outer #main .narrow-shown a:focus {
  background: #fbc982 !important;
  background-image: none !important;
  color: #02111f !important;
  text-decoration: none !important;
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

#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main .action.hidden,
#outer #main li.hidden:not(.narrow-shown),
#outer .actions a.hidden,
#outer a.hidden {
  display: none !important;
}

#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}

#outer #main [style*="display: none"],
#outer #main [style*="display:none"] {
  display: none !important;
}

#outer #main input[type="hidden"] {
  display: none !important;
}

#footer {
  position: relative;
  overflow: hidden;
  color: rgba(181, 201, 209, 0.45);
  border: none;
  border-top: 1px solid rgba(251, 201, 130, 0.14);
  padding: 4.4em 2.5em 3.8em !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: radial-gradient(circle 2.09px at 81.49% 14.17%, rgba(205, 224, 235, 0.164) 0%, rgba(205, 224, 235, 0.057) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.90px at 98.41% 88.26%, rgba(205, 224, 235, 0.268) 0%, rgba(205, 224, 235, 0.094) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 2.26px at 84.91% 12.23%, rgba(205, 224, 235, 0.22) 0%, rgba(205, 224, 235, 0.077) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 3.17px at 98.52% 53.63%, rgba(251, 201, 130, 0.243) 0%, rgba(251, 201, 130, 0.085) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 2.01px at 85.22% 29.11%, rgba(205, 224, 235, 0.522) 0%, rgba(205, 224, 235, 0.183) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.98px at 25.81% 48.4%, rgba(251, 201, 130, 0.349) 0%, rgba(251, 201, 130, 0.122) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.91px at 43.19% 25.9%, rgba(205, 224, 235, 0.502) 0%, rgba(205, 224, 235, 0.176) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 2.12px at 36.69% 6.36%, rgba(251, 201, 130, 0.177) 0%, rgba(251, 201, 130, 0.062) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.93px at 39.74% 37.4%, rgba(205, 224, 235, 0.697) 0%, rgba(205, 224, 235, 0.244) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 2.24px at 31.09% 0.65%, rgba(251, 201, 130, 0.67) 0%, rgba(251, 201, 130, 0.234) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 2.03px at 90.31% 8.37%, rgba(205, 224, 235, 0.654) 0%, rgba(205, 224, 235, 0.229) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.90px at 16.39% 50.46%, rgba(205, 224, 235, 0.591) 0%, rgba(205, 224, 235, 0.207) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.91px at 24.54% 75.01%, rgba(205, 224, 235, 0.19) 0%, rgba(205, 224, 235, 0.066) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.92px at 77.34% 26.45%, rgba(205, 224, 235, 0.207) 0%, rgba(205, 224, 235, 0.072) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 2.96px at 78.86% 35.3%, rgba(205, 224, 235, 0.515) 0%, rgba(205, 224, 235, 0.18) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.98px at 1.74% 72.17%, rgba(205, 224, 235, 0.377) 0%, rgba(205, 224, 235, 0.132) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.95px at 76.67% 11.12%, rgba(251, 201, 130, 0.296) 0%, rgba(251, 201, 130, 0.104) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.91px at 67.28% 68.53%, rgba(205, 224, 235, 0.694) 0%, rgba(205, 224, 235, 0.243) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 2.04px at 90.13% 12.73%, rgba(251, 201, 130, 0.575) 0%, rgba(251, 201, 130, 0.201) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 3.27px at 74.83% 33.43%, rgba(205, 224, 235, 0.2) 0%, rgba(205, 224, 235, 0.07) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.90px at 26.56% 59.58%, rgba(251, 201, 130, 0.205) 0%, rgba(251, 201, 130, 0.072) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.94px at 3.75% 5.1%, rgba(205, 224, 235, 0.571) 0%, rgba(205, 224, 235, 0.2) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.92px at 98.75% 78.65%, rgba(251, 201, 130, 0.367) 0%, rgba(251, 201, 130, 0.128) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.93px at 53.5% 44.37%, rgba(251, 201, 130, 0.308) 0%, rgba(251, 201, 130, 0.108) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 2.45px at 59.38% 79.21%, rgba(205, 224, 235, 0.7) 0%, rgba(205, 224, 235, 0.245) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 2.25px at 10.96% 44.95%, rgba(251, 201, 130, 0.425) 0%, rgba(251, 201, 130, 0.149) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.95px at 42.6% 79.42%, rgba(205, 224, 235, 0.505) 0%, rgba(205, 224, 235, 0.177) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 3.03px at 30.82% 98.92%, rgba(205, 224, 235, 0.419) 0%, rgba(205, 224, 235, 0.147) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.92px at 99.0% 22.43%, rgba(205, 224, 235, 0.542) 0%, rgba(205, 224, 235, 0.19) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 1.90px at 25.78% 65.37%, rgba(251, 201, 130, 0.246) 0%, rgba(251, 201, 130, 0.086) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.90px at 69.84% 55.36%, rgba(251, 201, 130, 0.148) 0%, rgba(251, 201, 130, 0.052) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 1.90px at 20.68% 70.49%, rgba(205, 224, 235, 0.695) 0%, rgba(205, 224, 235, 0.243) 45%, rgba(205, 224, 235, 0) 100%),
    radial-gradient(circle 3.14px at 61.13% 41.38%, rgba(251, 201, 130, 0.144) 0%, rgba(251, 201, 130, 0.05) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(circle 2.62px at 18.64% 64.64%, rgba(251, 201, 130, 0.234) 0%, rgba(251, 201, 130, 0.082) 45%, rgba(251, 201, 130, 0) 100%),
    radial-gradient(64% 62% at 50% 122%, rgba(251, 201, 130, 0.13) 0%, rgba(251, 201, 130, 0.05) 44%, rgba(251, 201, 130, 0) 100%),
    linear-gradient(to bottom, #02111f 0%, #001321 52%, #00080f 100%);
  background-repeat: no-repeat;
}

#footer ul.navigation {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: center !important;
  float: none !important;
  width: auto !important;
  max-width: 1040px !important;
  margin: 0 auto !important;
  position: relative;
  z-index: 2;
}

#footer ul.navigation > li,
#footer ul.navigation > li.module {
  float: none !important;
  width: auto !important;
  flex: 1 1 210px !important;
  max-width: 300px !important;
  margin: 0 1.5em 1.4em !important;
  text-align: center !important;
}

#footer ul.navigation:before {
  content: "\2726   \2726   \2726";
  display: block;
  width: 100%;
  text-align: center;
  margin: 0 0 2.6em;
  color: rgba(251, 201, 130, 0.4);
  font-size: 0.8em;
  letter-spacing: 0.9em;
  text-indent: 0.9em;
  text-shadow: 0 0 18px rgba(251, 201, 130, 0.4);
  flex: 0 0 100% !important;
}

#footer ul.navigation,
#footer .module {
  padding: 0 !important;
}

#footer a,
#footer a:link,
#footer a:visited {
  text-decoration: none !important;
  border: none !important;
  color: rgba(181, 201, 209, 0.42) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  letter-spacing: 0.01em !important;
  font-size: 0.8em !important;
  line-height: 2 !important;
}

#footer a:hover,
#footer a:focus {
  background: transparent !important;
  color: #fbc982 !important;
  text-shadow: 0 0 16px rgba(251, 201, 130, 0.5) !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  color: #fbc982 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.28em !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.7em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(181, 201, 209, 0.1) !important;
  text-shadow: none !important;
}

#footer li {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#footer .menu li form.button_to,
#footer ul li form.button_to,
#footer li form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  box-shadow: none !important;
}

#footer .menu li button,
#footer ul li form.button_to button,
#footer li button,
#footer li input[type="submit"] {
  appearance: none !important;
  display: inline !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: rgba(181, 201, 209, 0.42) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  letter-spacing: 0.01em !important;
  line-height: 2 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#footer .menu li button:hover,
#footer .menu li button:focus,
#footer ul li form.button_to button:hover,
#footer ul li form.button_to button:focus,
#footer li button:hover,
#footer li button:focus {
  background: none !important;
  background-image: none !important;
  box-shadow: none !important;
  color: #fbc982 !important;
  text-decoration: none !important;
}

#outer #main p.muted.notice,
#outer #main .muted.notice {
  display: none !important;
}

#outer [hidden],
#outer #main [hidden],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"] {
  display: none !important;
}

svg > rect {
  display: none;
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
  max-width: 100% !important;
  filter: grayscale(100%) invert(98%) sepia(70%) saturate(211%) hue-rotate(352deg) brightness(109%) contrast(109%) !important;
}