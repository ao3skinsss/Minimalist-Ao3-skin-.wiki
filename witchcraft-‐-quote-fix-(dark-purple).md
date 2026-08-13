```css

body {
  background: #0b0710;
  color: #ede0c4;
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, "Bookman Old Style", Georgia, serif;
}

html,
#outer,
#outer .wrapper {
  background: #0b0710 !important;
}

.wrapper {
  box-shadow: none;
}

h1,
h2,
h3 {
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif;
  font-weight: normal;
  color: #c8a548;
}

h4,
h5,
h6,
.heading {
  color: #ede0c4;
}

a,
a:link,
a:visited {
  color: #c3aee0;
  text-decoration: none;
}

a:hover,
a:focus {
  color: #c8a548;
  text-decoration: none;
  text-shadow: 0 0 12px rgba(200, 165, 72, 0.55);
}

#header {
  position: relative;
  padding: 1.4em 0 0;
}

#header:before {
  content: "";
  display: block;
  width: 284px;
  height: 12px;
  margin: 0 auto 1.1em;
  background: radial-gradient(circle 6px at 4.3px 6px, #0b0710 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 36px 6px, #0b0710 5.6px, transparent 6.1px),
    radial-gradient(circle 12px at 62.2px 6px, #0b0710 11.6px, transparent 12.1px),
    radial-gradient(circle 6px at 100px 6px, #0b0710 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 184px 6px, #0b0710 5.6px, transparent 6.1px),
    radial-gradient(circle 12px at 221.8px 6px, #0b0710 11.6px, transparent 12.1px),
    radial-gradient(circle 6px at 248px 6px, #0b0710 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 279.7px 6px, #0b0710 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 6px 6px, rgba(200, 165, 72, 0.72) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 40px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 74px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 108px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 142px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 176px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 210px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 244px 6px, rgba(200, 165, 72, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 278px 6px, rgba(200, 165, 72, 0.72) 5.4px, transparent 5.9px);
  background-repeat: no-repeat;
  background-color: #0b0710;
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
  margin: 0 auto 0.75em;
}

#header .heading:before,
#header .heading:after {
  content: "";
  position: absolute;
  top: 0.1em;
  width: 2px;
  height: 2px;
  border-radius: 50%;
  background: rgba(200, 165, 72, 0.75);
}

#header .heading:before {
  left: 0;
  box-shadow: 17px 25px 0 -0.2px #c8a548,
    20px -21px 0 -0.85px #c3aee0,
    27px 0px 0 -0.85px #ede0c4,
    35px 65px 0 -0.45px #ede0c4,
    38px 29px 0 -0.65px #c8a548,
    56px 16px 0 -0.45px #c8a548,
    57px 35px 0 -0.85px #c8a548,
    62px 83px 0 -0.45px #ede0c4,
    91px 37px 0 0.2px #c8a548,
    97px 6px 0 -0.65px #9b8fb8,
    98px 101px 0 -0.85px #ede0c4,
    125px -5px 0 -0.65px #7a6a94,
    160px 117px 0 -0.85px #ede0c4,
    178px 3px 0 -0.45px #7a6a94,
    179px 118px 0 -0.2px #9b8fb8,
    182px 45px 0 -0.2px #9b8fb8,
    187px 22px 0 0.2px #c3aee0,
    239px -1px 0 -0.85px #ede0c4,
    251px 66px 0 -0.2px #ede0c4,
    264px 115px 0 0.2px #ede0c4,
    318px 109px 0 -0.85px #7a6a94,
    359px 109px 0 -0.85px #ede0c4,
    389px 77px 0 -0.85px #7a6a94,
    411px 52px 0 -0.85px #c8a548,
    419px 79px 0 -0.65px #ede0c4,
    422px 100px 0 0.2px #c8a548,
    427px 14px 0 -0.2px #9b8fb8,
    443px -14px 0 -0.65px #ede0c4,
    448px 41px 0 -0.85px #c8a548,
    450px 93px 0 -0.85px #ede0c4,
    463px 54px 0 -0.45px #ede0c4,
    486px 128px 0 -0.85px #ede0c4,
    537px -7px 0 -0.45px #c3aee0,
    550px 39px 0 -0.2px #ede0c4;
}

#header .heading:after {
  right: 0;
  box-shadow: -6px 31px 0 -0.65px #7a6a94,
    -18px -3px 0 -0.85px #ede0c4,
    -21px 128px 0 -0.65px #7a6a94,
    -34px 32px 0 -0.65px #7a6a94,
    -100px 66px 0 -0.85px #7a6a94,
    -106px -1px 0 -0.2px #ede0c4,
    -120px 46px 0 -0.85px #c8a548,
    -133px 76px 0 -0.65px #c3aee0,
    -148px 14px 0 -0.2px #ede0c4,
    -159px 55px 0 -0.2px #ede0c4,
    -160px 30px 0 -0.45px #ede0c4,
    -167px 87px 0 -0.45px #ede0c4,
    -188px 40px 0 -0.85px #9b8fb8,
    -192px 14px 0 -0.65px #ede0c4,
    -209px 75px 0 -0.45px #ede0c4,
    -213px 14px 0 -0.65px #7a6a94,
    -217px 46px 0 -0.65px #7a6a94,
    -233px 2px 0 -0.2px #ede0c4,
    -265px -21px 0 0.2px #9b8fb8,
    -275px 19px 0 -0.2px #c8a548,
    -279px 113px 0 -0.85px #ede0c4,
    -311px -13px 0 -0.85px #9b8fb8,
    -314px 110px 0 0.2px #9b8fb8,
    -384px 102px 0 -0.45px #c8a548,
    -405px 32px 0 -0.85px #ede0c4,
    -428px 103px 0 -0.2px #7a6a94,
    -436px -19px 0 -0.65px #9b8fb8,
    -450px 26px 0 -0.2px #7a6a94,
    -470px 102px 0 -0.85px #c8a548,
    -483px 127px 0 -0.85px #7a6a94,
    -494px 55px 0 0.2px #7a6a94,
    -500px 81px 0 -0.45px #c8a548,
    -529px 19px 0 -0.45px #c8a548,
    -547px -4px 0 -0.85px #c8a548;
}

#header .heading a {
  color: #ede0c4;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif;
  font-size: 2.9em;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  text-shadow: 0 0 30px rgba(75, 42, 99, 0.95),
    0 0 60px rgba(75, 42, 99, 0.6);
}

#header .heading a:hover {
  color: #c8a548;
  text-decoration: none;
}

#header .primary {
  background: transparent;
  border-top: 3px double #c8a548;
  border-bottom: 3px double rgba(200, 165, 72, 0.4);
  box-shadow: none;
  float: none;
  text-align: center;
  padding: 0.15em 0;
}

#header .primary li,
#header .primary .search {
  float: none;
  display: inline-block;
}

#header .primary > li + li:before {
  content: "❦";
  color: rgba(200, 165, 72, 0.45);
  font-size: 0.62em;
  vertical-align: middle;
}

#header .primary a,
#header .user a,
#header #greeting a {
  color: #ede0c4;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Century Gothic", "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.26em;
  font-size: 0.66em;
}

#header .primary a:hover,
#header .primary a:focus,
#header .primary .dropdown:hover > a,
#header .primary .open > a {
  background: transparent;
  color: #c8a548;
  text-decoration: none;
  text-shadow: 0 0 12px rgba(200, 165, 72, 0.7);
}

#header .primary .menu,
#header ul.menu,
#header #user_nav .menu {
  background: #1a0f26 !important;
  background-image: none !important;
  border: 3px double #c8a548 !important;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.75) !important;
  text-align: left;
}

#header .primary .menu li,
#header ul.menu li {
  background: transparent !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.14) !important;
}

#header .primary .menu a,
#header ul.menu a {
  background: transparent !important;
  background-image: none !important;
  color: #ede0c4 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.64em !important;
}

#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: #4b2a63 !important;
  color: #c8a548 !important;
  text-decoration: none !important;
}

#header .search input,
#header #site_search input {
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(200, 165, 72, 0.5);
  border-radius: 0;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.64em !important;
  color: #ede0c4 !important;
}

#header .search,
#header .search:hover,
#header .search:focus,
#header #site_search,
#header #site_search:hover,
#header #site_search:focus {
  background: transparent !important;
  background-image: none !important;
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
  border-bottom: 1px solid #c8a548 !important;
  box-shadow: none !important;
  outline: none !important;
  color: #c8a548 !important;
}

#header .user {
  opacity: 0.5;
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
  color: #c8a548 !important;
  text-decoration: none !important;
}

#small_login {
  background: #1a0f26;
  border: 3px double #c8a548;
  text-align: left;
}

#outer #header h2.collections {
  background: #4b2a63 !important;
  color: #c8a548 !important;
  border-radius: 0 !important;
}

#dashboard,
#dashboard ul,
#dashboard li {
  border: none;
  background: transparent;
}

#dashboard a {
  color: #c3aee0;
  background: transparent;
  border: none;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.64em;
}

#dashboard a:hover,
#dashboard a:focus {
  color: #c8a548;
  background: transparent;
  text-decoration: underline;
}

#dashboard .heading,
#dashboard h4.heading,
#dashboard h4.landmark.heading {
  background: transparent !important;
  background-image: none !important;
  color: #c8a548 !important;
  border: none !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  padding: 0.7em 0 0.5em !important;
  margin: 1.3em 0 0.2em !important;
}

#dashboard .heading a,
#dashboard h4.heading a {
  background: transparent !important;
  color: #c8a548 !important;
}

#dashboard .heading:before,
#dashboard h4.heading:before {
  content: "❦ ";
}

#dashboard .current,
#dashboard span.current {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  color: #c8a548 !important;
  border: none !important;
  border-bottom: 1px solid #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  padding: 0.4em 0 0.3em !important;
}

#dashboard .current a {
  background: transparent !important;
  color: #c8a548 !important;
}

#dashboard .actions {
  background: transparent;
  background-image: none;
  border: none;
  border-radius: 0;
  box-shadow: none;
}

#outer #dashboard,
#outer #dashboard.region.own {
  border-color: rgba(200, 165, 72, 0.35) !important;
  box-shadow: none !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  background: rgba(200, 165, 72, 0.4) !important;
  border-color: rgba(200, 165, 72, 0.4) !important;
  height: 1px !important;
}

#main {
  max-width: 72em;
  margin: 0 auto;
  padding: 2em 3vw 6em;
  border-left: 1px solid rgba(200, 165, 72, 0.08);
  border-right: 1px solid rgba(200, 165, 72, 0.08);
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
  font-size: 2.2em;
  text-align: center;
  letter-spacing: 0.08em;
  margin: 1em 0 0.4em;
  color: #c8a548;
  text-shadow: 0 0 30px rgba(75, 42, 99, 0.95);
}

#main h2.heading:after {
  content: "❦   ✦   ❦";
  display: block;
  margin: 0.5em auto 1.2em;
  color: rgba(200, 165, 72, 0.5);
  font-size: 0.34em;
  letter-spacing: 0.5em;
}

.preface .byline {
  text-align: center;
}

input,
textarea,
select {
  background: #150c20;
  color: #ede0c4;
  border: 1px solid rgba(200, 165, 72, 0.3);
  border-radius: 0;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.6);
}

input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background: #150c20 !important;
  background-image: none !important;
  color: #ede0c4 !important;
  border-color: #c8a548 !important;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.6), 0 0 16px rgba(200, 165, 72, 0.22) !important;
  outline: none !important;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  background: #150c20 !important;
  background-image: none !important;
  color: #ede0c4 !important;
  border: 1px solid rgba(200, 165, 72, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.6) !important;
  padding: 0.55em 0.7em !important;
  max-width: 100% !important;
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.92em !important;
  cursor: pointer !important;
}

#outer input[type="file"]::file-selector-button {
  appearance: none;
  background: #150c20;
  background-image: none;
  border: 3px double #c8a548;
  border-radius: 0;
  box-shadow: inset 0 0 14px rgba(75, 42, 99, 0.55);
  color: #c8a548;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.72em;
  font-weight: normal;
  padding: 0.65em 1.4em;
  margin: 0 1.2em 0 0;
  cursor: pointer;
}

#outer input[type="file"]::file-selector-button:hover {
  background: #c8a548;
  color: #0b0710;
  border-color: #c8a548;
}

#outer input[type="file"]::-webkit-file-upload-button {
  appearance: none;
  background: #150c20;
  background-image: none;
  border: 3px double #c8a548;
  border-radius: 0;
  box-shadow: inset 0 0 14px rgba(75, 42, 99, 0.55);
  color: #c8a548;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.72em;
  font-weight: normal;
  padding: 0.65em 1.4em;
  margin: 0 1.2em 0 0;
  cursor: pointer;
}

#outer input[type="file"]::-webkit-file-upload-button:hover {
  background: #c8a548;
  color: #0b0710;
  border-color: #c8a548;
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
#outer #main .navigation select,
#outer #main .actions button,
#outer #main button[type="submit"],
#outer #main .pagination button,
#outer #main .button {
  appearance: none !important;
  background: #150c20 !important;
  background-image: none !important;
  border: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 14px rgba(75, 42, 99, 0.55) !important;
  text-shadow: none !important;
  color: #c8a548 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  padding: 0.65em 1.4em !important;
  text-decoration: none !important;
}

#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination button:hover,
#outer #main button[type="submit"]:hover {
  background: #c8a548 !important;
  color: #0b0710 !important;
  border-color: #c8a548 !important;
  box-shadow: 0 0 22px rgba(200, 165, 72, 0.45) !important;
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
  background: #4b2a63 !important;
  background-image: none !important;
  color: #c8a548 !important;
  border: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  padding: 0.65em 1.4em !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #c8a548 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.3 !important;
  cursor: default !important;
  border-color: rgba(200, 165, 72, 0.25) !important;
  color: rgba(237, 224, 196, 0.4) !important;
}

#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover {
  background: #150c20 !important;
  color: rgba(237, 224, 196, 0.4) !important;
  border-color: rgba(200, 165, 72, 0.25) !important;
  box-shadow: none !important;
}

#outer #main fieldset legend {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  color: #c8a548 !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 1.35em !important;
  text-transform: none !important;
  letter-spacing: 0.04em !important;
}

#outer #main fieldset legend:before {
  content: "❦ ";
  font-size: 0.65em;
  vertical-align: 0.22em;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  appearance: none !important;
  display: inline-block !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
  background: #150c20 !important;
  border: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #c8a548 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.48em !important;
  padding: 0.65em 1.4em !important;
}

#outer #main fieldset legend .action:hover,
#outer #main fieldset legend .action:focus {
  background: #c8a548 !important;
  color: #0b0710 !important;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  background: #1a0f26 !important;
  border: 3px double #c8a548 !important;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.75) !important;
  border-radius: 0 !important;
}

#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  background: transparent !important;
  border: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  background: transparent !important;
  color: #ede0c4 !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: #4b2a63 !important;
  color: #c8a548 !important;
  text-decoration: none !important;
}

#outer #main .feedback .actions {
  text-align: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main li.blurb {
  position: relative !important;
  background: #1a0f26;
  border: 3px double rgba(200, 165, 72, 0.55);
  border-radius: 0;
  box-shadow: inset 0 0 0 1px rgba(75, 42, 99, 0.7),
    inset 0 0 90px rgba(75, 42, 99, 0.55),
    0 14px 34px rgba(0, 0, 0, 0.6);
  padding: 2em 2.2em 2.2em;
  margin: 0 0 2.2em;
}

#outer #main li.blurb:hover {
  border-color: #c8a548;
  box-shadow: inset 0 0 0 1px rgba(75, 42, 99, 0.9),
    inset 0 0 110px rgba(75, 42, 99, 0.75),
    0 14px 34px rgba(0, 0, 0, 0.7),
    0 0 30px rgba(200, 165, 72, 0.18);
}

#outer #main li.blurb:before {
  position: absolute;
  top: 0.85em;
  left: 1.1em;
  color: rgba(200, 165, 72, 0.75);
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  font-size: 0.62em;
  letter-spacing: 0.32em;
  line-height: 1;
  content: "✦";
}

#outer #main li.blurb:after {
  content: "❦";
  position: absolute;
  bottom: 0.7em;
  right: 1em;
  color: rgba(200, 165, 72, 0.55);
  font-size: 0.85em;
  line-height: 1;
}

#outer #main .blurb .header,
#outer #main .blurb .header .heading,
#outer #main .blurb h4.heading,
#outer #main .blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main .blurb .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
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
  margin: 0 0 1rem 0 !important;
  padding: 0 0 0.8rem 0 !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.22) !important;
  list-style: none !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 1.5em 0.3em 0 !important;
  padding: 0 !important;
  line-height: 1.5 !important;
  vertical-align: baseline !important;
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
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 11px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  white-space: normal !important;
  color: #c3aee0 !important;
}

#outer #main .blurb .required-tags .rating-explicit .text {
  color: #b3323f !important;
  text-shadow: 0 0 14px rgba(179, 50, 63, 0.5) !important;
}

#outer #main .blurb .required-tags .rating-notrated .text,
#outer #main .blurb .required-tags .rating-none .text,
#outer #main .blurb .required-tags .warning-no .text,
#outer #main .blurb .required-tags .category-none .text {
  color: rgba(237, 224, 196, 0.45) !important;
}

#outer #main .blurb .required-tags .warning-yes .text {
  color: #b3323f !important;
}

#outer #main .blurb .required-tags .warning-choosenotto .text {
  color: #c8a548 !important;
}

#outer #main .blurb .required-tags .complete-yes .text {
  color: #c8a548 !important;
}

#outer #main .blurb .required-tags .complete-no .text {
  color: #c98fa6 !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb .datetime {
  display: block !important;
  position: absolute !important;
  top: 0.3em !important;
  right: 2.6em !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: right !important;
  color: rgba(200, 165, 72, 0.5) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 9px !important;
  line-height: 1 !important;
  white-space: nowrap !important;
}

#outer #main .blurb h4.heading {
  font-size: 0 !important;
  line-height: 1.2 !important;
  margin: 0 !important;
}

#outer #main .blurb h4.heading a[rel="author"] {
  font-size: 10px !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  letter-spacing: 0.26em !important;
  text-transform: uppercase !important;
  color: #9d86bd !important;
  text-decoration: none !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: " ❦ " !important;
  font-size: 10px !important;
  letter-spacing: 0.26em !important;
  color: rgba(200, 165, 72, 0.6) !important;
}

#outer #main .blurb h4.heading a:first-of-type {
  display: block !important;
  position: relative !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 34px !important;
  line-height: 1.15 !important;
  letter-spacing: 0.05em !important;
  text-transform: none !important;
  color: #ede0c4 !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.35) !important;
  padding-bottom: 0.14em !important;
  margin: 0 0 9px 0 !important;
  text-shadow: 0 0 32px rgba(75, 42, 99, 0.9) !important;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #c8a548 !important;
  text-decoration: none !important;
  border-bottom-color: #c8a548 !important;
  text-shadow: 0 0 20px rgba(200, 165, 72, 0.45) !important;
}

#outer #main .blurb h4.heading a:first-of-type:visited {
  color: #a99878 !important;
  border-bottom-color: rgba(200, 165, 72, 0.16) !important;
}

#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag,
#outer #main dl.meta dd.fandom,
#outer #main dl.meta dd.fandom a,
#outer #main dl.meta dd.fandom a.tag {
  color: #5f9c7f !important;
  font-weight: bold !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-style: normal !important;
  color: #d4c7a8 !important;
  line-height: 1.85 !important;
  border: none !important;
  padding-left: 0 !important;
}

#outer #main .blurb dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.2em 2.5em 0 0 !important;
  padding: 0.9em 0 0 0 !important;
  border: none !important;
  border-top: 1px solid rgba(200, 165, 72, 0.22) !important;
  text-align: left !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  color: rgba(237, 224, 196, 0.55) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.64em !important;
  line-height: 1.8 !important;
}

#outer #main .blurb dl.stats dd {
  margin-right: 1.5em !important;
  color: #c8a548 !important;
}

dl.meta {
  background: #1a0f26;
  border: 3px double rgba(200, 165, 72, 0.45);
  border-radius: 0;
  box-shadow: inset 0 0 80px rgba(75, 42, 99, 0.5);
  padding: 1.6em 1.6em;
  font-size: 0.94em;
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
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: none !important;
  letter-spacing: 0.1em !important;
  font-size: 1em !important;
  font-weight: normal !important;
  color: #c3aee0 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dt,
#outer #main dl.meta dt a {
  color: rgba(200, 165, 72, 0.72) !important;
  letter-spacing: 0.16em !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #b3323f !important;
  font-weight: bold !important;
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

#outer #main dl.work.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  width: 100% !important;
  max-width: 52rem !important;
  margin: 1.6em auto 0 !important;
  padding: 2.6rem 3.4vw 1.7rem !important;
  background: #150c20 !important;
  border: 3px double rgba(200, 165, 72, 0.4) !important;
  border-bottom: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
}

#outer #main dl.work.meta > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 7em !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 1.6em 0.5em 0 !important;
  border: none !important;
  background: transparent !important;
  box-sizing: border-box !important;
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
  padding: 0 0 0.5em 0 !important;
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

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag {
  color: #c3aee0 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  text-decoration: none !important;
  background: none !important;
}

#outer #main .blurb .tags li.relationships a {
  text-transform: uppercase !important;
  font-weight: bold !important;
  color: #ede0c4 !important;
}

#outer #main dl.meta dd.relationship,
#outer #main dl.meta dd.relationship a,
#outer #main dl.meta dd.relationship a.tag {
  text-transform: none !important;
  font-weight: bold !important;
  color: #ede0c4 !important;
}

#outer #main .blurb .tags li.relationships a[href*="*s*"],
#outer #main dl.meta dd.relationship a[href*="*s*"] {
  border-bottom: 1px solid #c8a548 !important;
  padding-bottom: 1px !important;
}

#outer #main .blurb .tags li.relationships a[href*="*a*"],
#outer #main dl.meta dd.relationship a[href*="*a*"] {
  border-bottom: none !important;
}

#outer #main .blurb .tags li.freeforms,
#outer #main .blurb .tags li.freeforms a {
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  text-transform: lowercase !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.05em !important;
  font-size: 0.95em !important;
  color: #9d86bd !important;
}

#outer #main dl.meta dd.freeform,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag {
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.04em !important;
  font-size: 1.06em !important;
  color: #9d86bd !important;
}

#outer #main .blurb .tags li.warnings,
#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #b3323f !important;
  text-transform: lowercase !important;
  font-weight: bold !important;
}

#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #b3323f !important;
  text-transform: none !important;
  font-weight: bold !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(237, 224, 196, 0.45) !important;
  font-weight: normal !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Choose"],
#outer #main dl.meta dd.warning a.tag[href*="Choose"] {
  color: #c8a548 !important;
  font-weight: bold !important;
}

#outer a.tag {
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  color: #c3aee0 !important;
  text-decoration: none !important;
}

#outer a.tag[href*="*s*"] {
  font-weight: bold !important;
}

#outer a.tag[href*="Hurt*s*"],
#outer a.tag[href*="Comfort*s*"],
#outer a.tag[href*="Rape*s*"],
#outer a.tag[href*="Dom*s*"],
#outer a.tag[href*="Panic Attacks*s*"],
#outer a.tag[href*="Fate*s*"],
#outer a.tag[href*="AC*s*DC"] {
  font-weight: normal !important;
}

#outer a.tag:hover,
#outer li:hover > a.tag {
  background: #c8a548 !important;
  color: #0b0710 !important;
  text-shadow: none !important;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #1a0f26;
  color: #ede0c4;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: #4b2a63;
  color: #c8a548;
}

li.added.tag {
  background: rgba(75, 42, 99, 0.45);
  border: 1px solid rgba(200, 165, 72, 0.4);
  border-radius: 0;
  color: #ede0c4;
}

#workskin {
  width: 100%;
  max-width: 52rem;
  margin: 0 auto 2.5em;
  padding: 1.6rem 3.4vw 3.4rem;
  font-size: 1.22em;
  background: #150c20;
  border: 3px double rgba(200, 165, 72, 0.4);
  border-top: none;
  border-radius: 0;
  box-shadow: none;
  box-sizing: border-box;
}

.userstuff {
  line-height: 2;
  color: #e4d7bb;
}

#workskin .userstuff {
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, "Bookman Old Style", Georgia, serif;
}

.userstuff a {
  color: #c8a548;
  text-decoration: underline;
}

.userstuff blockquote {
  background: rgba(75, 42, 99, 0.35);
  border: none;
  border-left: 3px double #c8a548;
  padding: 1em 1.6em;
  color: #e4d7bb;
  font-style: italic;
}

.userstuff hr {
  border: 0;
  height: 0;
  margin: 2.8em auto;
  text-align: center;
  overflow: visible;
}

.userstuff hr:after {
  content: "❦   ✦   ☾   ✦   ❦";
  display: block;
  color: rgba(200, 165, 72, 0.65);
  letter-spacing: 0.5em;
  font-size: 0.8em;
  line-height: 0;
}

.chapter .title,
.preface .title {
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif;
  font-weight: normal;
  text-align: center;
  font-size: 1.7em;
  line-height: 1.4;
  padding-bottom: 0.2em;
  color: #c8a548 !important;
  letter-spacing: 0.06em;
  text-shadow: 0 0 26px rgba(75, 42, 99, 0.9);
}

.chapter .title,
.chapter .title a,
.preface .title,
.preface .title a {
  background: none !important;
  background-clip: border-box !important;
  color: #c8a548 !important;
}

.chapter .title:after {
  content: "❦";
  display: block;
  margin: 0.4em auto 0;
  font-size: 0.5em;
  color: rgba(200, 165, 72, 0.55);
}

#workskin div.userstuff[role="article"] p:first-of-type:first-letter,
#workskin div.userstuff p:first-of-type:first-letter {
  float: left;
  margin: 0.04em 0.12em 0 0;
  padding: 0;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif;
  font-size: 5.6em;
  line-height: 0.74;
  font-weight: normal;
  color: #c8a548;
  text-shadow: 0 0 24px rgba(75, 42, 99, 0.95),
    0 0 48px rgba(200, 165, 72, 0.25);
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: #0b0710 !important;
  color: #5f9c7f !important;
  border: 1px solid rgba(200, 165, 72, 0.2) !important;
  border-radius: 0 !important;
  padding: 0.2em 0.4em !important;
}

#workskin .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent !important;
  color: #ede0c4 !important;
  border-color: rgba(200, 165, 72, 0.2) !important;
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
  margin: 0 !important;
}

#outer #main .kudos,
#outer #main p.kudos,
#outer #main .kudos p {
  background: rgba(75, 42, 99, 0.3) !important;
  border: none !important;
  border-left: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2em 0 !important;
  padding: 1.2em 1.5em !important;
  color: #c3aee0 !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.9em !important;
  line-height: 2.1 !important;
}

#outer #main .kudos p {
  background: transparent !important;
  border-left: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .kudos:before,
#outer #main p.kudos:before {
  content: "❦ THOSE WHO LEFT LIGHT ❦" !important;
  display: block !important;
  margin-bottom: 0.9em !important;
  color: #c8a548 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
}

#outer #main .kudos a,
#outer #main .kudos a:link,
#outer #main .kudos a:visited {
  color: #c3aee0 !important;
  text-decoration: none !important;
  border: none !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
}

#outer #main .kudos a:hover,
#outer #main .kudos a:focus {
  color: #c8a548 !important;
  background: transparent !important;
  text-decoration: underline !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  background: transparent !important;
  border: none !important;
  border-left: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  font-size: 0.64em !important;
  line-height: 1.8 !important;
}

#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats dd.kudos a,
#outer #main .stats .kudos a {
  color: #c8a548 !important;
}

#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  border-left: 3px double #c8a548 !important;
  margin: 2em 0 !important;
  padding: 1.2em 1.5em !important;
  font-size: 1em !important;
}

#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "❦ THOSE WHO LEFT LIGHT ❦" !important;
  display: block !important;
  font-size: 0.64em !important;
}

#outer #main li.comment {
  display: block !important;
  background: rgba(26, 15, 38, 0.85) !important;
  border: none !important;
  border-left: 3px double rgba(200, 165, 72, 0.35) !important;
  border-top: 1px solid rgba(200, 165, 72, 0.1) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.6rem 1.5rem !important;
  margin: 0 0 3.5rem 0 !important;
  overflow: hidden !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #c8a548 !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 1.1em !important;
  padding: 0 !important;
  margin: 0 0 1rem 0 !important;
}

#outer #main li.comment .byline a {
  color: #c8a548 !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  margin-top: 0.35rem !important;
  color: rgba(237, 224, 196, 0.35) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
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
  border: 1px solid rgba(200, 165, 72, 0.55) !important;
  box-shadow: 0 0 0 3px #150c20,
    0 0 0 4px rgba(200, 165, 72, 0.3),
    0 0 20px rgba(75, 42, 99, 0.8) !important;
  border-radius: 50% !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 58px !important;
  height: 58px !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  background: transparent !important;
  border: none !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-style: normal !important;
  color: #e4d7bb !important;
  font-size: 0.98em !important;
  line-height: 1.85 !important;
}

#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  margin: 1.2rem 0 0 0 !important;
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
  background: transparent !important;
  border: 1px solid rgba(200, 165, 72, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: rgba(237, 224, 196, 0.45) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.66em !important;
  padding: 0.65em 1.4em !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied {
  color: #c8a548 !important;
  border-color: #c8a548 !important;
}

#outer #main .comment .actions label,
#outer #main li.comment .actions label {
  cursor: pointer !important;
}

#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main #inbox-filters label {
  color: #ede0c4 !important;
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
  background: #1a0f26 !important;
  background-image: none !important;
  border-color: rgba(200, 165, 72, 0.2) !important;
  box-shadow: none !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #c3aee0 !important;
}

#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  background: #0b0710 !important;
  color: #ede0c4 !important;
  border: 1px solid rgba(200, 165, 72, 0.3) !important;
  border-radius: 0 !important;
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

#outer #main #work-filters,
#outer #main #work-filters *,
#outer #main #bookmark-filters,
#outer #main #bookmark-filters *,
#outer #main.filtered .filters,
#outer #main.filtered .filters * {
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, Georgia, serif !important;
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

#main.filtered .filters {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
  box-sizing: border-box !important;
}

#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #c8a548 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
}

#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: 0.03em !important;
  font-weight: normal !important;
  color: #c8a548 !important;
}

.filters .indicator:before {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #c8a548 !important;
  box-shadow: none !important;
}

.filters [type="radio"] + .indicator:before {
  border-radius: 50% !important;
}

.filters [type="checkbox"]:checked + .indicator:before,
.filters [type="radio"]:checked + .indicator:before {
  background: #c8a548 !important;
  background-image: none !important;
  border-color: #c8a548 !important;
  box-shadow: 0 0 12px rgba(200, 165, 72, 0.5) !important;
}

.filters .exclude [type="checkbox"]:checked + .indicator:before {
  background: #b3323f !important;
  background-image: none !important;
  border-color: #b3323f !important;
  box-shadow: 0 0 12px rgba(179, 50, 63, 0.5) !important;
}

.filters,
.filters .expander,
.filters .heading,
.filters legend,
.filters label {
  color: #ede0c4 !important;
}

#stat_chart,
#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions,
#outer #main.stats-index h2.heading,
#outer #main.stats-index h3.heading {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 3rem 0 0 0 !important;
  padding: 1.4rem 2.6rem 1.8rem !important;
  background: #1a0f26 !important;
  border: 3px double rgba(200, 165, 72, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 80px rgba(75, 42, 99, 0.5) !important;
  box-sizing: border-box !important;
  overflow: visible !important;
  font-size: 1em !important;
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
  padding: 18px 2em 18px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
  color: rgba(237, 224, 196, 0.55) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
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
  padding: 18px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
  text-align: right !important;
  color: #c8a548 !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-size: 1.9em !important;
  line-height: 1 !important;
  text-shadow: 0 0 24px rgba(75, 42, 99, 0.9) !important;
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
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
  box-shadow: none !important;
  padding: 1.2rem 0 !important;
  margin: 0 !important;
  width: 100% !important;
  box-sizing: border-box !important;
  text-align: left !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 11px !important;
  color: #c3aee0 !important;
  line-height: 1.8 !important;
}

#outer #main.stats-index .index li a {
  color: #c3aee0 !important;
  text-decoration: none !important;
}

#outer #main.stats-index .index li a:hover {
  background: #4b2a63 !important;
  color: #c8a548 !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 25px !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: #ede0c4 !important;
  border: none !important;
  border-bottom: 3px double rgba(200, 165, 72, 0.4) !important;
  padding-bottom: 0.3em !important;
  margin: 2.6rem 0 0.5rem 0 !important;
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: both !important;
  display: block !important;
  width: 100% !important;
  margin: 0.5rem 0 0 0 !important;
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
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  font-size: 1.02em !important;
  color: rgba(237, 224, 196, 0.55) !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd a,
#outer #main.stats-index .index dl.stats dd {
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  font-size: 1.02em !important;
  color: #c8a548 !important;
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
  border: none !important;
  border-left: none !important;
  padding-left: 0 !important;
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
  box-shadow: none !important;
  border-radius: 0 !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite li a:focus,
#outer #main.home .favorite li a:hover,
#outer #main.home .favorite li a:focus {
  background: #c8a548 !important;
  color: #0b0710 !important;
  text-decoration: none !important;
  text-shadow: none !important;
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
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.03em !important;
  color: #c8a548 !important;
  border-top: none !important;
  border-bottom: none !important;
}

#outer #main.home .browse a,
#outer #main .browse .index a,
#outer #main ul.menu a,
#outer #main.home ul li a {
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.64em !important;
  color: #c3aee0 !important;
  text-decoration: none !important;
}

#outer #main.home .browse p {
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.9 !important;
  color: rgba(237, 224, 196, 0.5) !important;
  max-width: 34em !important;
  margin: 0 0 2.4em 0 !important;
}

#outer #main.home .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  border-top: 3px double #c8a548 !important;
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
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
}

#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  padding: 1.2em 0 1.2em 3.2em !important;
  background: none !important;
  color: #ede0c4 !important;
  text-decoration: none !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-size: 22px !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 28px !important;
  color: rgba(200, 165, 72, 0.5) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.24em !important;
  line-height: 1 !important;
}

#outer #main.home .browse li:nth-child(1) a:before {
  content: "I" !important;
}

#outer #main.home .browse li:nth-child(2) a:before {
  content: "II" !important;
}

#outer #main.home .browse li:nth-child(3) a:before {
  content: "III" !important;
}

#outer #main.home .browse li:nth-child(4) a:before {
  content: "IV" !important;
}

#outer #main.home .browse li:nth-child(5) a:before {
  content: "V" !important;
}

#outer #main.home .browse li:nth-child(6) a:before {
  content: "VI" !important;
}

#outer #main.home .browse li:nth-child(7) a:before {
  content: "VII" !important;
}

#outer #main.home .browse li:nth-child(8) a:before {
  content: "VIII" !important;
}

#outer #main.home .browse li:nth-child(9) a:before {
  content: "IX" !important;
}

#outer #main.home .browse li:nth-child(10) a:before {
  content: "X" !important;
}

#outer #main.home .browse li:nth-child(11) a:before {
  content: "XI" !important;
}

#outer #main.home .browse li:nth-child(12) a:before {
  content: "XII" !important;
}

#outer #main.home .browse li a:hover,
#outer #main.home .browse li a:focus {
  background: none !important;
  color: #c8a548 !important;
  text-decoration: none !important;
  text-shadow: 0 0 24px rgba(200, 165, 72, 0.45) !important;
}

#outer #main.home .browse li a:hover:before {
  color: #c8a548 !important;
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

#outer #main .primary.header {
  display: flow-root !important;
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
  border-radius: 50% !important;
  box-shadow: 0 0 0 3px #0b0710,
    0 0 0 4px rgba(200, 165, 72, 0.5),
    0 0 24px rgba(75, 42, 99, 0.85) !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  max-width: 64px !important;
  max-height: 64px !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding-left: 68px !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  margin: 0 !important;
  width: 48px !important;
  height: 48px !important;
  border-radius: 50% !important;
  overflow: hidden !important;
  box-shadow: 0 0 0 2px #0b0710, 0 0 0 3px rgba(200, 165, 72, 0.5) !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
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
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 10px !important;
  color: rgba(237, 224, 196, 0.4) !important;
}

#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #c8a548 !important;
  font-weight: bold !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(200, 165, 72, 0.2) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.3em 0 0 0 !important;
  padding: 1.3em 0 0 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  color: #d4c7a8 !important;
  font-style: italic !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  width: 100% !important;
  margin: 2rem 0 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border-top: 3px double #c8a548 !important;
  box-sizing: border-box !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1.1em 1.5em 1.1em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
  color: rgba(237, 224, 196, 0.45) !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.4 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1.1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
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
  color: #ede0c4 !important;
  text-decoration: none !important;
  border: none !important;
  font-size: 1.15em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a:hover {
  color: #c8a548 !important;
  text-decoration: underline !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(237, 224, 196, 0.45) !important;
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
  padding-bottom: 0.6em !important;
  border-bottom: 3px double #c8a548 !important;
}

#outer #main.works-navigate h2.heading:after {
  content: none !important;
}

#outer #main.works-navigate h2.heading a {
  color: #c8a548 !important;
  text-decoration: none !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
  margin: 0 !important;
  padding: 1em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #ede0c4 !important;
  text-decoration: none !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 1.05em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #c8a548 !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: rgba(237, 224, 196, 0.35) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
}

th,
thead td {
  background: transparent;
  color: #c8a548;
  border-bottom: 3px double #c8a548;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  font-size: 0.66em;
  font-weight: normal;
}

td {
  background: transparent;
  border-bottom: 1px solid rgba(200, 165, 72, 0.12);
  color: #ede0c4;
}

.listbox {
  background: transparent;
  border: 1px solid rgba(200, 165, 72, 0.2);
  border-radius: 0;
  box-shadow: none;
}

.listbox .heading {
  color: #c8a548;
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
  box-shadow: none !important;
}

#outer #main .listbox .index li,
#outer #main .listbox .index li:nth-child(odd),
#outer #main .listbox .index li:nth-child(even),
#outer #main .index li:nth-of-type(odd),
#outer #main .index li:nth-of-type(even) {
  background: transparent !important;
}

h4.viewed {
  background: transparent;
  color: rgba(237, 224, 196, 0.5);
}

.pagination {
  text-align: center;
}

.pagination a {
  color: #c3aee0;
}

#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  display: inline-block !important;
  background: #c8a548 !important;
  background-image: none !important;
  border: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: 0 0 20px rgba(200, 165, 72, 0.4) !important;
  color: #0b0710 !important;
  padding: 0.65em 1.4em !important;
}

#outer .notice,
#outer #main .notice,
#outer #main p.notice,
#outer #main ul.notice,
#outer #main div.notice,
#outer #main dd.notice,
#outer #main .notes,
#outer #main ul.notes,
#outer #main .footnote,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .flash.notice,
#outer #main .userstuff .notes {
  background: rgba(75, 42, 99, 0.3) !important;
  background-image: none !important;
  color: #ede0c4 !important;
  border: none !important;
  border-left: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
}

#outer #main .notice li,
#outer #main .notice p,
#outer #main .notes li,
#outer #main .notes p,
#outer #main .footnote li,
#outer #main .footnote p {
  background: transparent !important;
  color: #ede0c4 !important;
}

#outer #main .notice a,
#outer #main .notes a,
#outer #main .footnote a {
  color: #c8a548 !important;
}

#outer .caution,
#outer #main .caution,
#outer #main .flash.caution {
  background: rgba(200, 165, 72, 0.12) !important;
  background-image: none !important;
  color: #ede0c4 !important;
  border: none !important;
  border-left: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer .error,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .flash.error,
#outer #main .flash.alert {
  background: rgba(179, 50, 63, 0.16) !important;
  background-image: none !important;
  color: #f0c0c6 !important;
  border: none !important;
  border-left: 3px solid #b3323f !important;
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
  background: #1a0f26 !important;
  color: #ede0c4 !important;
  border: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.8) !important;
}

#outer #tos_prompt a {
  color: #c8a548 !important;
  text-decoration: underline !important;
}

#outer #main select option {
  background: #1a0f26;
  color: #ede0c4;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #1a0f26 !important;
  background-image: none !important;
  border-color: rgba(200, 165, 72, 0.2) !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #ede0c4 !important;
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
  border: 1px solid rgba(200, 165, 72, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: 0 0 0 3px #0b0710, 0 0 24px rgba(75, 42, 99, 0.8) !important;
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

#footer {
  position: relative;
  background: #0b0710;
  color: rgba(237, 224, 196, 0.4);
  border-top: 3px double rgba(200, 165, 72, 0.3);
  opacity: 0.55;
  padding: 4em 2.5em 3.5em !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#footer:hover {
  opacity: 1;
}

#footer:before {
  content: "❦   ✦   ☾   ✦   ❦";
  display: block;
  text-align: center;
  margin: 0 0 2.5em;
  color: rgba(200, 165, 72, 0.4);
  font-size: 0.85em;
  letter-spacing: 0.6em;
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
  color: rgba(237, 224, 196, 0.4) !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  letter-spacing: 0.03em !important;
  font-size: 0.8em !important;
  line-height: 2 !important;
}

#footer a:hover,
#footer a:focus {
  background: transparent !important;
  color: #c8a548 !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  color: #c8a548 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border-bottom: 1px solid rgba(200, 165, 72, 0.15) !important;
}

#footer .heading:before {
  content: "❦ ";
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
  color: rgba(237, 224, 196, 0.4) !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  letter-spacing: 0.03em !important;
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
  color: #c8a548 !important;
  text-decoration: none !important;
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

#outer #main li.blurb ul.actions,
#outer #main li.blurb .actions,
#outer #main li.blurb .navigation.actions {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 1.3em 0 0 0 !important;
  padding: 0 1.7em 0 0 !important;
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
  margin: 0.4em 0 0 0.45em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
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
  overflow: hidden !important;
  background: transparent !important;
  box-shadow: 0 0 0 2px #0b0710, 0 0 0 3px rgba(200, 165, 72, 0.5) !important;
}

#outer #main li.collection.blurb .header .icon img,
#outer #main li.collection.blurb .header p.icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  max-width: 48px !important;
  max-height: 48px !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.collection.blurb .header .heading,
#outer #main li.collection.blurb .header h4.heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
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
  color: #c8a548 !important;
  border: none !important;
  border-bottom: 3px double rgba(200, 165, 72, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
}

#outer #main .listbox .heading a,
#outer #main .listbox > .heading a,
#outer #main .listbox h3.heading a,
#outer #main ul.media .heading a {
  background: transparent !important;
  color: #c8a548 !important;
  text-decoration: none !important;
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
  width: 15px !important;
  height: 15px !important;
  min-width: 15px !important;
  min-height: 15px !important;
  margin: 0 0.55em 0 0 !important;
  padding: 0 !important;
  border: 1px solid #c8a548 !important;
  border-radius: 0 !important;
  background: #150c20 !important;
  background-image: none !important;
  box-shadow: inset 0 0 8px rgba(75, 42, 99, 0.6) !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: middle !important;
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
  background: #c8a548 !important;
  background-image: none !important;
  border-color: #c8a548 !important;
  box-shadow: 0 0 12px rgba(200, 165, 72, 0.5) !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 1px !important;
  left: 4.5px !important;
  width: 3px !important;
  height: 7px !important;
  border: solid #0b0710 !important;
  border-width: 0 2px 2px 0 !important;
  border-radius: 0 !important;
  transform: rotate(45deg) !important;
}

#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked {
  background: #b3323f !important;
  border-color: #b3323f !important;
  box-shadow: 0 0 12px rgba(179, 50, 63, 0.5) !important;
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main fieldset label,
#outer #main form label {
  color: #ede0c4 !important;
  cursor: pointer !important;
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
  border-color: rgba(200, 165, 72, 0.2) !important;
  box-shadow: none !important;
  color: #ede0c4 !important;
}

#outer #main form dt,
#outer #main form dt label,
#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main form .required,
#outer #main .post dt {
  color: rgba(200, 165, 72, 0.8) !important;
}

#outer #main form .heading,
#outer #main form h3,
#outer #main form h4,
#outer #main .post .heading {
  background: transparent !important;
  background-image: none !important;
  color: #c8a548 !important;
  border-color: rgba(200, 165, 72, 0.3) !important;
  box-shadow: none !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
}

#outer #main form li.added.tag,
#outer #main li.added.tag {
  background: rgba(75, 42, 99, 0.45) !important;
  border: 1px solid rgba(200, 165, 72, 0.4) !important;
  border-radius: 0 !important;
  color: #ede0c4 !important;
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
  background: #150c20 !important;
  background-image: none !important;
  color: #ede0c4 !important;
  border: 1px solid rgba(200, 165, 72, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.6) !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #dashboard:before,
#outer #dashboard:after,
#dashboard:before,
#dashboard:after {
  display: none !important;
  content: none !important;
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
  background-image: none !important;
  box-shadow: none !important;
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
  border-top: 1px solid rgba(200, 165, 72, 0.18) !important;
  margin: 1em 0 0 0 !important;
  padding: 0.7em 0 0 0 !important;
  background: transparent !important;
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
  margin: 0 0 0.3em 0 !important;
  padding: 0 !important;
  text-align: right !important;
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
  text-align: right !important;
  line-height: 1.4 !important;
}

#outer #main .bookmark p.status .private .text,
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .private ~ .text,
#outer #main .bookmark p.status .rec ~ .text {
  letter-spacing: 0.22em !important;
  font-size: 10px !important;
  line-height: 1.4 !important;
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
  margin: 1.3em 0 0 0 !important;
  padding: 0 1.7em 0 0 !important;
  text-align: right !important;
  box-sizing: border-box !important;
  line-height: 1.25 !important;
}

#outer #main li.blurb ul.actions li,
#outer #main li.blurb .actions li {
  position: static !important;
  float: none !important;
  display: inline-block !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0.45em 0 0 0.45em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  line-height: 1.25 !important;
  vertical-align: top !important;
}

#outer #main .blurb h4.heading {
  text-align: center !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h4.heading a:first-of-type:link,
#outer #main .blurb h4.heading a:first-of-type:visited {
  display: table !important;
  margin: 0 auto 9px auto !important;
}

#outer #dashboard,
#outer #dashboard.region.own,
#outer #inner #dashboard,
#dashboard,
#dashboard.region.own {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(200, 165, 72, 0.28) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1em 1.2em 1.4em !important;
  box-sizing: border-box !important;
}

#outer #dashboard > h4.landmark.heading,
#outer #dashboard > .landmark,
#dashboard > h4.landmark.heading,
#dashboard > .landmark {
  display: block !important;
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

#outer #dashboard ul.navigation.actions:first-of-type,
#dashboard ul.navigation.actions:first-of-type {
  border-top: none !important;
  margin-top: 0 !important;
  padding-top: 0 !important;
}

#outer #main li.blurb {
  display: flow-root !important;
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
  margin: 1.2em 0 0 0 !important;
  padding: 0 1.7em 0 0 !important;
  text-align: right !important;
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
  text-align: left !important;
  color: rgba(237, 224, 196, 0.5) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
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
  background: rgba(179, 50, 63, 0.16) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px solid #b3323f !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #f0c0c6 !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.85em !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.02em !important;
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
  border-color: #b3323f !important;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.6) !important;
}

#outer #main .actions input[type="checkbox"],
#outer #main .actions input[type="radio"],
#outer #main .actions label input[type="checkbox"],
#outer #main li.comment input[type="checkbox"],
#outer #main .filters input[type="checkbox"],
#outer #main .filters input[type="radio"],
#outer #main #inbox-filters input[type="radio"],
#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  width: 15px !important;
  height: 15px !important;
  min-width: 15px !important;
  min-height: 15px !important;
  max-width: 15px !important;
  max-height: 15px !important;
  padding: 0 !important;
  border-width: 1px !important;
  border-style: solid !important;
  border-color: #c8a548 !important;
  line-height: 1 !important;
  vertical-align: middle !important;
}

#outer #main .actions label,
#outer #main li.comment .actions label {
  display: inline-block !important;
  line-height: 1.25 !important;
}

#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main .action.hidden,
#outer #main li.hidden:not(.narrow-shown),
#outer .actions a.hidden,
#outer a.hidden {
  display: none !important;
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

#outer #main .notes,
#outer #main div.notes,
#outer #main .notes.module,
#outer #main #notes,
#outer #main .preface .notes,
#outer #main .afterword .notes,
#outer #main .end.notes,
#outer #main .preface .summary,
#outer #main .afterword .summary {
  background: rgba(75, 42, 99, 0.26) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: 100% !important;
  max-width: 52rem !important;
  margin: 1.6em auto !important;
  padding: 1.2em 1.7em !important;
  box-sizing: border-box !important;
  color: #e4d7bb !important;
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
  margin: 0 0 0.55em 0 !important;
  padding: 0 !important;
  color: #c8a548 !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 1.15em !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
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
  color: #e4d7bb !important;
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, "Bookman Old Style", Georgia, serif !important;
  font-style: normal !important;
  line-height: 1.9 !important;
}

#outer #main .notes p + p,
#outer #main .preface .summary p + p {
  margin-top: 0.9em !important;
}

#outer #main .notes a,
#outer #main .notes a:link,
#outer #main .notes a:visited,
#outer #main .preface .summary a {
  color: #c8a548 !important;
  text-decoration: underline !important;
}

#outer #main .chapter,
#outer #main .chapter .preface,
#outer #main .preface,
#outer #main .preface .module,
#outer #main .afterword,
#outer #main .afterword .module,
#outer #main .chapter .title,
#outer #main .preface .title,
#outer #main #workskin .heading,
#outer #main #workskin .module {
  border-color: rgba(200, 165, 72, 0.28) !important;
}

#outer #main .chapter .title a,
#outer #main .preface .title a {
  border-bottom-color: rgba(200, 165, 72, 0.45) !important;
}

#outer #main ol.comment.index li.comment,
#outer #main .index li.comment,
#outer #main .inbox li.comment,
#outer #main li.comment:nth-of-type(odd),
#outer #main li.comment:nth-of-type(even),
#outer #main li.comment {
  background: rgba(26, 15, 38, 0.85) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px double rgba(200, 165, 72, 0.35) !important;
  border-top: 1px solid rgba(200, 165, 72, 0.1) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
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
  background-image: none !important;
  border: 3px double #c8a548 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 14px rgba(75, 42, 99, 0.55) !important;
  color: #c8a548 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  line-height: 1.25 !important;
  padding: 0.65em 1.4em !important;
  margin: 0.6em auto !important;
  text-decoration: none !important;
}

#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover,
#outer #main .narrow-shown a:focus {
  background: #c8a548 !important;
  color: #0b0710 !important;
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

#outer #main a#go_to_filters,
#outer #main .narrow-shown a {
  font-size: 0.66em !important;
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
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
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

#outer #main .filters ul.expandable,
#outer #main .filters ul.expandable.secondary,
#outer #main #work-filters ul.expandable.secondary,
#outer #main #bookmark-filters ul.expandable.secondary {
  border: none !important;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters {
  background: #0b0710 !important;
  background-image: none !important;
  padding: 1.2em 1.2em 2em !important;
  box-sizing: border-box !important;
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

#outer #main dl.meta {
  display: flow-root !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd {
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd,
#outer #main dl.work.meta > dd ul,
#outer #main dl.work.meta > dd li,
#outer #main dl.work.meta > dd a,
#outer #main dl.work.meta > dd a.tag,
#outer #main dl.work.meta > dd span,
#outer #main dl.work.meta > dd dl.stats,
#outer #main dl.work.meta > dd dl.stats dt,
#outer #main dl.work.meta > dd dl.stats dd {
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

#outer #main dl.meta dl.stats dd {
  margin-right: 1.2em !important;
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

#outer #main .userstuff blockquote,
#outer #main .summary blockquote,
#outer #main .notes blockquote,
#outer #main blockquote.userstuff blockquote {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 1.4em 2.2em !important;
  padding: 1em 1.6em !important;
  background: transparent !important;
  border: none !important;
  border-left: 3px double #c8a548 !important;
  color: #e4d7bb !important;
  font-style: italic !important;
}

#outer #main .summary > blockquote.userstuff,
#outer #main .notes > blockquote.userstuff,
#outer #main .preface .summary > blockquote.userstuff,
#outer #main .afterword .summary > blockquote.userstuff {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-style: normal !important;
}