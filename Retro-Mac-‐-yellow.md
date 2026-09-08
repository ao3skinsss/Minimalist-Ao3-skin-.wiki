```css

ul,
ol,
li,
dl,
dt,
dd,
fieldset,
form,
legend,
h1,
h2,
h3,
h4,
h5,
h6,
blockquote,
p {
  list-style: none;
  margin: 0;
  padding: 0;
}

p,
li,
dd {
  margin: 0.643em 0;
}

#outer img {
  vertical-align: baseline;
}

#outer.wrapper {
  float: left;
  width: 100%;
}

#outer #main {
  position: relative;
  min-height: 450px;
}

#outer #main:after,
#outer li.blurb:after,
#outer .comment:after,
#outer #header:after {
  content: "";
  display: block;
  height: 0;
  font-size: 0;
  clear: both;
  visibility: hidden;
}

#outer .clear {
  clear: both;
  height: 0;
  border: 0;
  margin: 0;
  opacity: 0;
}

#outer #inner {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  max-width: 1240px;
  margin: 0 auto;
}

#outer #dashboard {
  flex: 1 1 240px;
  min-width: 0;
  position: relative;
}

#outer #dashboard ul {
  float: none;
  display: block;
  position: relative;
}

#outer #dashboard a,
#outer #dashboard span.current {
  display: block;
  white-space: normal;
  height: auto;
  word-wrap: break-word;
}

#outer #main {
  flex: 1 1 640px;
  min-width: 0;
}

#outer #main.dashboard {
  flex: 999 1 640px;
}

#outer #header {
  position: relative;
}

#outer #header .menu,
#outer #small_login {
  display: none;
  position: absolute;
  width: 20em;
  z-index: 55;
}

#outer #header .open .menu,
#outer #header .dropdown:hover .menu,
#outer #header .dropdown:focus-within .menu,
#outer .open+#small_login,
#outer #header .menu li {
  display: block;
  float: none;
}

#outer #header #greeting .menu {
  right: 0;
}

#outer .actions>li,
#outer .blurb li,
#outer .stats>*,
#outer .meta ul li {
  display: inline;
}

#outer .actions form {
  display: inline;
}

#outer ol.pagination {
  text-align: center;
  clear: right;
  margin: 0.643em auto;
}

#outer .secondary {
  position: absolute;
  z-index: 54;
  right: 2.5em;
  overflow: hidden;
}

#outer #main .work.navigation .secondary {
  right: 0;
  top: 2.411em;
}

#outer #main .work.navigation .download .secondary {
  position: static;
}

#outer .hidden:not(.narrow-shown):not([style*="display"]),
#outer .actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer .actions a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden:not(.narrow-shown):not([style*="display"]) {
  display: none;
}

#outer ul#skiplinks,
#outer .landmark,
#outer .landmark a {
  font-size: 0;
  line-height: 0;
  height: 0;
  margin: 0;
  clear: both;
  color: transparent;
  opacity: 0;
}

#outer #header .landmark,
#outer .actions .landmark {
  clear: none;
}

#outer .module {
  position: relative;
}

#outer li.blurb {
  display: block;
  position: relative;
  clear: left;
  overflow: visible;
}

#outer .blurb .module {
  float: none;
}

#outer .blurb .header .heading,
#outer .blurb .header ul {
  display: block;
}

#outer .blurb ul li,
#outer .blurb dd ul li,
#outer .tags li {
  display: inline;
}

#outer div.comment,
#outer li.comment {
  position: relative;
  overflow: visible;
  text-align: left;
}

#outer .comment div.icon {
  float: left;
}

#outer .comment .actions {
  float: none;
  text-align: right;
}

#outer .comment .posted {
  float: right;
}

#outer .thread .thread {
  margin-left: 3%;
}

#outer #footer {
  float: left;
  width: 100%;
  position: relative;
}

html,
body,
#outer {
  background-color: #fbe9b0 !important;
  background-image: linear-gradient(45deg,#f0bc22 25%,transparent 25%,transparent 75%,#f0bc22 75%),linear-gradient(45deg,#f0bc22 25%,transparent 25%,transparent 75%,#f0bc22 75%) !important;
  background-size: 4px 4px !important;
  background-position: 0 0,2px 2px !important;
}

.wrapper,
#outer .wrapper {
  background: transparent !important;
  box-shadow: none !important;
  border: none !important;
}

body {
  color: #3a2a05;
  font-family: Geneva,Verdana,"Lucida Grande","Helvetica Neue",sans-serif;
  font-size: 13px;
  line-height: 1.6;
}

::selection {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

a,
a:link,
a:visited {
  color: #3a2a05;
  text-decoration: none;
}

a:hover,
a:focus {
  color: #3a2a05;
  background-color: #e0a800;
  text-decoration: none;
}

h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-weight: normal;
  color: #3a2a05;
}

#header .menu,
#header .primary .menu,
#header ul.menu,
#header .user .menu {
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 3px 0 !important;
  text-align: left;
}

#header .menu li,
#header .primary .menu li,
#header ul.menu li {
  float: none !important;
  background: transparent !important;
  border: none !important;
}

#header .menu a,
#header .primary .menu a,
#header ul.menu a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 13px !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  padding: 3px 18px 3px 14px !important;
}

#header .menu a:hover,
#header .menu a:focus,
#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#small_login {
  background: #fffdf2;
  border: 2px solid #a07c14;
  border-radius: 0;
  box-shadow: inset 0 0 0 2px #fffdf2,inset 0 0 0 3px #a07c14,3px 3px 0 #3a2a05;
  padding: 14px;
  text-align: left;
}

#outer #small_login .actions a,
#outer #small_login .action {
  appearance: none !important;
  display: inline-block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  padding: 3px 14px !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer;
}

#outer #small_login input[type="submit"],
#outer #small_login button[type="submit"] {
  appearance: none !important;
  display: inline-block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: 0 0 0 2px #fffdf2,0 0 0 4px #a07c14 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  padding: 3px 14px !important;
  margin: 5px 7px !important;
  text-transform: none !important;
  cursor: pointer;
}

#outer #small_login .actions a:hover,
#outer #small_login .actions a:focus,
#outer #small_login .action:hover,
#outer #small_login input[type="submit"]:hover,
#outer #small_login input[type="submit"]:focus,
#outer #small_login button[type="submit"]:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #header #greeting .icon img,
#outer #header .user .icon img {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #header h2.collections {
  height: auto !important;
  min-height: 0 !important;
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
}

#main {
  position: relative !important;
  background: #fffdf2 !important;
  max-width: 940px;
  margin: 28px auto 34px !important;
  padding: 44px 34px 46px !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 3px 3px 0 #3a2a05 !important;
}

#main:before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 17px;
  border-bottom: 1px solid #a07c14;
  background-color: #fffdf2;
  background-image: linear-gradient(#fffdf2,#fffdf2),linear-gradient(#e0a800,#e0a800),linear-gradient(#fffdf2,#fffdf2),linear-gradient(#fffdf2,#fffdf2),linear-gradient(to bottom,#a07c14 1px,#fffdf2 1px);
  background-size: 9px 9px,11px 11px,13px 13px,100% 3px,100% 2px;
  background-position: 10px 4px,9px 3px,8px 2px,0 100%,0 3px;
  background-repeat: no-repeat,no-repeat,no-repeat,repeat-x,repeat;
}

#main:after {
  content: "";
  position: absolute;
  bottom: 0;
  right: 0;
  width: 16px;
  height: 16px;
  border-left: 1px solid #a07c14;
  border-top: 1px solid #a07c14;
  background-color: #fffdf2;
  background-image: linear-gradient(#fffdf2,#fffdf2),linear-gradient(#e0a800,#e0a800),linear-gradient(#fffdf2,#fffdf2),linear-gradient(#e0a800,#e0a800);
  background-size: 6px 6px,8px 8px,7px 7px,9px 9px;
  background-position: 6px 6px,5px 5px,2px 2px,1px 1px;
  background-repeat: no-repeat;
}

#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .listbox,
#outer .toggled,
#outer .dynamic,
#outer .expandable,
#outer .secondary,
#outer .own,
#outer .thread,
#outer .even,
#outer .odd,
#outer .system,
#outer .splash,
#outer .picture,
#outer .userstuff blockquote,
#outer fieldset,
#outer form dl,
#outer legend,
#outer th,
#outer td {
  background-image: none !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main dl.index dd:nth-of-type(even),
#outer #main .statistics .index li:nth-of-type(odd),
#outer #main .statistics .index li:nth-of-type(even),
#outer #main .splash li:nth-of-type(odd),
#outer #main .splash li:nth-of-type(even),
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash .favorite li:nth-of-type(even) a,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd,
#outer #main .thread .even,
#outer #main .thread .odd,
#outer #main tr:nth-of-type(even) td,
#outer #main .listbox .index li:nth-of-type(odd),
#outer #main .listbox .index li:nth-of-type(even) {
  background: transparent !important;
  background-image: none !important;
}

#main h2.heading {
  display: flex;
  align-items: center;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-size: 23px;
  letter-spacing: 0.01em;
  text-align: center;
  margin: 4px 0 26px;
}

#main h2.heading>a,
#main h2.heading>img,
#main h2.heading>span,
#main h2.heading>em,
#main h2.heading>strong {
  margin: 0 0.28em;
}

#main h2.heading:before,
#main h2.heading:after {
  content: "";
  flex: 1 1 0;
  min-width: 14px;
  height: 11px;
  margin: 0 16px;
  background-image: linear-gradient(to bottom,#a07c14 1px,#fffdf2 1px);
  background-size: 100% 2px;
}

.userstuff {
  color: #3a2a05;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif;
  line-height: 1.8;
}

#workskin {
  max-width: 640px;
  margin: 0 auto;
  font-size: 14px;
}

#workskin .userstuff {
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif;
}

.userstuff a {
  border-bottom: 1px dotted #a07c14;
}

.userstuff blockquote {
  border-left: 2px solid #a07c14;
  padding-left: 16px;
  margin-left: 0;
  color: #3a2a05;
}

.userstuff hr {
  border: 0;
  border-top: 2px dotted #a07c14;
  width: 25%;
  margin: 2em auto;
}

.preface .byline {
  text-align: center;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-size: 14px;
}

.chapter .title {
  display: flex;
  align-items: center;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-size: 18px;
  text-align: center;
  color: #3a2a05;
}

.chapter .title>a,
.chapter .title>span {
  margin: 0 0.28em;
}

.chapter .title:before,
.chapter .title:after {
  content: "";
  flex: 1 1 0;
  min-width: 14px;
  height: 9px;
  margin: 0 14px;
  background-image: linear-gradient(to bottom,#a07c14 1px,#fffdf2 1px);
  background-size: 100% 2px;
}

.chapter .title,
.chapter .title a,
.preface .title,
.preface .title a {
  background: none !important;
  color: #3a2a05 !important;
}

#workskin h3.heading {
  font-size: 15px;
  border-bottom: 1px dotted #a07c14;
  padding-bottom: 3px;
}

#workskin div.userstuff[role="article"] p:first-of-type:first-letter,
#workskin div.userstuff p:first-of-type:first-letter {
  float: left;
  margin: 2px 6px 0 0;
  padding: 0;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-size: 46px;
  line-height: 0.8;
  font-weight: normal;
  color: #3a2a05;
}

#outer #main .userstuff code,
#outer #main .userstuff kbd,
#outer #main .userstuff samp,
#outer #main .userstuff tt {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  padding: 0 4px !important;
  font-family: Monaco,"Andale Mono","Courier New",monospace !important;
  font-size: 12px !important;
}

#outer #main .userstuff pre {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 3px 3px 0 #3a2a05 !important;
  padding: 12px 14px !important;
  overflow-x: auto !important;
  font-family: Monaco,"Andale Mono","Courier New",monospace !important;
}

#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border-color: #a07c14 !important;
}

#outer #main .userstuff img {
  max-width: 100% !important;
  height: auto !important;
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
#outer #main .pagination a {
  appearance: none !important;
  display: inline-block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  padding: 3px 14px !important;
  text-decoration: none !important;
  cursor: pointer;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border-color: #a07c14 !important;
  text-decoration: none !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"] {
  box-shadow: 0 0 0 2px #fffdf2,0 0 0 4px #a07c14 !important;
  margin: 5px 7px !important;
}

#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current,
#outer #main .pagination .current,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .navigation .current a {
  display: inline-block !important;
  background: #e0a800 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  padding: 3px 14px !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: inline !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #3a2a05 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
}

#outer #main .actions .disabled,
#outer #main .action.disabled,
#outer #main .actions span.defaulted {
  display: inline-block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: 1px dotted #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  opacity: 0.5 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  padding: 3px 14px !important;
}

input,
textarea,
select {
  background: #fffdf2;
  color: #3a2a05;
  border: 1px solid #a07c14;
  border-radius: 0;
  box-shadow: none;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif;
  font-size: 13px;
  padding: 4px 7px;
}

input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border-color: #a07c14 !important;
  box-shadow: 0 0 0 1px #a07c14 !important;
  outline: none !important;
}

#outer #main select option {
  background: #fffdf2;
  color: #3a2a05;
}

#outer fieldset,
#outer form dl,
#outer fieldset fieldset,
#outer fieldset dl dl,
#outer form blockquote.userstuff,
#outer .toggled form,
#outer .dynamic form {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer span.error {
  background: transparent !important;
  color: #3a2a05 !important;
  font-weight: bold !important;
}

#outer .LV_validation_message,
#outer .LV_validation_message.LV_invalid,
#outer .LV_validation_message.LV_valid {
  display: inline-block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  text-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  padding: 2px 8px !important;
  margin: 4px 0 0 !important;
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

#outer #main fieldset legend {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 16px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  display: inline-block !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
  font-size: 10px !important;
  padding: 2px 10px !important;
  border-radius: 6px !important;
}

#outer .symbol.question,
#outer span.symbol.question,
#outer a.help.symbol.question {
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 1px 1px 0 #3a2a05 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  text-decoration: none !important;
}

#outer .symbol.question span {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: inherit !important;
  font-size: 11px !important;
  padding: 0 2px !important;
}

#outer a.symbol.question:hover,
#outer a.symbol.question:focus,
#outer a.help:hover .symbol.question,
#outer a.help:focus .symbol.question {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer a.help:hover .symbol.question span,
#outer a.help:focus .symbol.question span {
  color: #3a2a05 !important;
}

#outer #main li.blurb {
  position: relative !important;
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  margin: 0 0 20px !important;
  padding: 0 18px 14px !important;
  overflow: visible !important;
}

#outer #main .blurb .header {
  display: block !important;
  margin: 0 !important;
}

#outer #main .blurb .header .heading,
#outer #main .blurb h4.heading,
#outer #main .blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main .blurb h4.heading {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  position: relative !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 -18px 12px !important;
  padding: 6px 98px !important;
  border-bottom: 1px solid #a07c14 !important;
  background-color: #fffdf2 !important;
  background-image: linear-gradient(to bottom,#a07c14 1px,#fffdf2 1px) !important;
  background-size: 100% 3px !important;
  background-position: 0 2px !important;
  background-repeat: repeat !important;
  text-align: center !important;
  font-size: 0 !important;
  line-height: 18px !important;
  min-height: 18px !important;
}

#outer #main .blurb h4.heading:before {
  content: "";
  position: absolute;
  top: 9px;
  left: 12px;
  width: 10px;
  height: 10px;
  margin: 0;
  background: #fffdf2;
  border: 1px solid #a07c14;
  box-shadow: 0 0 0 2px #fffdf2;
}

#outer #main .blurb h4.heading a,
#outer #main .blurb h4.heading a:link,
#outer #main .blurb h4.heading a:visited,
#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:first-of-type {
  display: block !important;
  flex: 0 1 auto !important;
  max-width: 100% !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 14px !important;
  font-weight: normal !important;
  line-height: 18px !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
  color: #3a2a05 !important;
  background: #fffdf2 !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 6px !important;
  text-decoration: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb h4.heading a:hover,
#outer #main .blurb h4.heading a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main .blurb h4.heading a:first-of-type:visited {
  border-bottom: 1px dotted #a07c14 !important;
}

#outer #main .blurb h4.heading a~a:before {
  content: "\00B7\00A0";
}

#outer #main .blurb h5.fandoms {
  margin: 0 0 6px !important;
  padding: 0 !important;
  text-align: center !important;
  font-size: 0 !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 13px !important;
  font-weight: normal !important;
  color: #3a2a05 !important;
  padding: 0 4px !important;
}

#outer #main .blurb h5.fandoms a~a:before {
  content: "\00B7\00A0";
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
  background-image: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
}

#outer #main .blurb ul.required-tags {
  display: block !important;
  text-align: center !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 3px 4px !important;
  padding: 0 !important;
  line-height: 1 !important;
  vertical-align: middle !important;
}

#outer #main .blurb ul.required-tags li a {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  background: transparent !important;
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
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  padding: 2px 6px !important;
  line-height: 1 !important;
  vertical-align: middle !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  padding: 0 !important;
  border: 0 !important;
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
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 10px !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  color: #3a2a05 !important;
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

#outer #main .blurb .required-tags .rating-notrated:after {
  content: "NR" !important;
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

#outer #main .blurb .required-tags .complete-yes:after {
  content: "COMPLETE" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "WIP" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "WARNINGS ?" !important;
}

#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .warning-yes {
  background: #e0a800 !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  content: "E" !important;
  color: #3a2a05 !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  content: "WARNINGS" !important;
  color: #3a2a05 !important;
}

#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .warning-no {
  display: none !important;
  margin: 0 !important;
}

#outer #main .blurb ul.required-tags li:has(.category-none),
#outer #main .blurb ul.required-tags li:has(.warning-no) {
  display: none !important;
  margin: 0 !important;
}

#outer #main .blurb .required-tags .external-work {
  display: inline-block !important;
  font-size: 0 !important;
  background: #fffdf2 !important;
  border: 1px dotted #a07c14 !important;
  padding: 2px 6px !important;
  line-height: 1 !important;
  vertical-align: middle !important;
}

#outer #main .blurb .required-tags .external-work:after {
  content: "OFF-SITE" !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.1em !important;
  color: #3a2a05 !important;
  white-space: nowrap !important;
}

#outer #main .blurb .datetime {
  display: block !important;
  position: absolute !important;
  top: 8px !important;
  right: 12px !important;
  z-index: 2 !important;
  max-width: 84px !important;
  margin: 0 !important;
  padding: 1px 5px !important;
  background: #fffdf2 !important;
  box-shadow: 0 0 0 2px #fffdf2 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
  line-height: 1.2 !important;
  white-space: nowrap !important;
}

#outer #main .blurb .tags {
  margin: 8px 0 !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag {
  color: #3a2a05 !important;
  background: none !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-decoration: none !important;
}

#outer #main .blurb .tags li.relationships a {
  font-weight: bold !important;
}

#outer #main .blurb .tags li.warnings,
#outer #main .blurb .tags li.warnings strong {
  display: inline !important;
  background: transparent !important;
  background-image: none !important;
  color: #3a2a05 !important;
  font-weight: normal !important;
  text-transform: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong a,
#outer #main .blurb .tags li.warnings strong a.tag {
  display: inline !important;
  background: #e0a800 !important;
  color: #3a2a05 !important;
  font-weight: normal !important;
  text-transform: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 3px !important;
}

#outer #main .blurb .tags li.warnings a.tag:hover,
#outer #main .blurb .tags li.warnings a.tag:focus,
#outer #main .blurb .tags li.warnings strong a.tag:hover,
#outer #main .blurb .tags li.warnings strong a.tag:focus {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  box-shadow: 0 0 0 1px #a07c14 !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-style: normal !important;
  font-size: 13px !important;
  color: #3a2a05 !important;
  line-height: 1.7 !important;
}

#outer #main .blurb dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 12px 0 0 !important;
  padding: 7px 0 0 !important;
  border: none !important;
  border-top: 1px dotted #a07c14 !important;
  text-align: center !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 0.3em 0 0 !important;
  padding: 0 !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 10px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.03em !important;
  line-height: 1.6 !important;
}

#outer #main .blurb dl.stats dd {
  margin-right: 1.1em !important;
}

#outer #main dl.stats {
  background: transparent !important;
}

#outer #main p.status,
#outer #main .blurb p.status {
  position: static !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  margin: 8px 0 !important;
}

#outer #main p.status a,
#outer #main p.status>span,
#outer #main p.status .symbol {
  display: inline-block !important;
  float: none !important;
  position: static !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  font-size: 0 !important;
  margin: 0 6px 0 0 !important;
  padding: 0 !important;
}

#outer #main p.status .text {
  position: static !important;
  display: inline-block !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.1em !important;
  line-height: 1.2 !important;
  padding: 2px 6px !important;
  white-space: nowrap !important;
}

#outer #main p.status .rec .text,
#outer #main p.status .private .text {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main li.blurb.draft {
  border: 2px dashed #a07c14 !important;
}

dl.meta {
  background: #fffdf2 !important;
  border: 2px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 0 2px #fffdf2,inset 0 0 0 3px #a07c14 !important;
  padding: 20px 22px !important;
  margin: 0 0 24px;
}

#outer #main dl.meta dt {
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
}

#outer #main dl.meta dd,
#outer #main dl.meta dd a,
#outer #main dl.meta .tags a,
#outer #main dl.meta .tags a.tag {
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dd.fandom a,
#outer #main dl.meta dd.relationship a {
  font-weight: bold !important;
}

#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning li,
#outer #main dl.meta dd.warning strong {
  background: transparent !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"],
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 3px !important;
}

#outer #main dl.meta dd.warning a[href*="Apply"],
#outer #main dl.meta dd.warning a[href*="Choose"] {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  padding: 0 3px !important;
}

#dashboard,
#outer #dashboard,
#outer #dashboard.region.own {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 4px 0 8px !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  display: none !important;
  content: none !important;
}

#dashboard ul {
  border: none !important;
  background: transparent !important;
  margin: 0 0 4px;
}

#dashboard ul+ul {
  border-top: 1px dotted #a07c14 !important;
  padding-top: 5px;
}

#dashboard li {
  background: transparent !important;
}

#dashboard a {
  display: block;
  color: #3a2a05;
  background: transparent;
  border: none;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif;
  font-size: 13px;
  text-transform: none;
  letter-spacing: 0;
  padding: 3px 16px;
}

#dashboard a:hover,
#dashboard a:focus {
  background: #e0a800;
  color: #3a2a05;
  text-decoration: none;
}

#dashboard .heading,
#dashboard h4.heading,
#dashboard h4.landmark.heading {
  background: #e0a800 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.05em !important;
  padding: 4px 16px !important;
  margin: 8px 0 4px !important;
}

#dashboard .heading a,
#dashboard h4.heading a {
  background: transparent !important;
  color: #3a2a05 !important;
  padding: 0 !important;
  display: inline !important;
}

#dashboard .current,
#dashboard span.current {
  display: block !important;
  background: #e0a800 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 13px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  padding: 3px 16px !important;
}

#dashboard .current a {
  background: transparent !important;
  color: #3a2a05 !important;
  padding: 0 !important;
  display: inline !important;
}

#dashboard .actions {
  background: transparent;
  background-image: none;
  border: none;
  border-radius: 0;
  box-shadow: none;
}

#outer #main .splash .module {
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  margin: 0 0 22px !important;
  padding: 0 16px 14px !important;
  overflow: visible !important;
}

#outer #main .splash .module h3.heading,
#outer #main .splash .module h4.heading {
  background: #e0a800 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 -16px 12px !important;
  padding: 4px 16px !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0.05em !important;
}

#outer #main .splash .module h3.heading a,
#outer #main .splash .module h4.heading a {
  background: transparent !important;
  color: #3a2a05 !important;
}

#outer #main .splash .module h3.heading a:hover,
#outer #main .splash .module h3.heading a:focus,
#outer #main .splash .module h4.heading a:hover,
#outer #main .splash .module h4.heading a:focus {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
}

#outer #main .splash .favorite li {
  background: transparent !important;
  border: none !important;
}

#outer #main .splash .favorite li a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 3px 6px !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 13px !important;
  color: #3a2a05 !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite li a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #main .splash .browse li a {
  display: block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 15px !important;
  text-align: center !important;
  text-decoration: none !important;
  padding: 8px 12px !important;
  margin: 0 0 10px !important;
}

#outer #main .splash .browse li a:hover,
#outer #main .splash .browse li a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main .splash .news,
#outer #main .splash .social,
#outer #main .splash .module.news,
#outer #main .splash .module.social,
#outer #main .splash ul.news,
#outer #main .splash li.news,
#outer #main .splash li.social,
#outer #main.home .news,
#outer #main.home .social,
#outer #main.home ul.news,
#outer #main.home .module.news,
#outer #main.home .module.social,
#outer #main .news.module,
#outer #main .social.module {
  display: none !important;
}

#outer #main li.comment {
  display: block !important;
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 14px 16px !important;
  margin: 0 0 16px !important;
  overflow: hidden !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 14px !important;
  font-weight: normal !important;
  padding: 0 !important;
  margin: 0 0 8px !important;
}

#outer #main li.comment .byline a {
  color: #3a2a05 !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  margin-top: 3px !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 9px !important;
  text-transform: uppercase !important;
  letter-spacing: 0.08em !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  width: 32px !important;
  height: 32px !important;
  margin: 0 10px 4px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 32px !important;
  height: 32px !important;
  border: none !important;
  border-radius: 0 !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #main .icon {
  background-image: none !important;
}

#outer #main li.blurb:not(.skin) .icon img {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module,
#outer #main div.primary.header {
  display: block !important;
  position: relative !important;
  box-sizing: border-box !important;
  min-height: 76px !important;
  margin: 0 0 20px !important;
  padding: 0 0 0 92px !important;
  overflow: visible !important;
}

#outer #main .primary.header p.icon,
#outer #main .primary.header>.icon,
#outer #main .primary.header div.icon {
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 72px !important;
  height: 72px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  overflow: hidden !important;
  text-align: center !important;
}

#outer #main .primary.header .icon a {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  overflow: hidden !important;
}

#outer #main .primary.header .icon img {
  display: block !important;
  box-sizing: border-box !important;
  width: 70px !important;
  height: 70px !important;
  max-width: 70px !important;
  max-height: 70px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #fffdf2 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #main .primary.header h2.heading,
#outer #main .primary.header .heading {
  clear: none !important;
  min-height: 0 !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main .primary.header h2.heading:before,
#outer #main .primary.header .heading:before {
  content: none !important;
  display: none !important;
}

#outer #main .primary.header .actions,
#outer #main .primary.header ul.actions,
#outer #main .primary.header p {
  clear: none !important;
  margin-left: 0 !important;
}

#outer #main li.skin.blurb .icon img,
#outer #main .skins .icon img {
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  max-width: 100% !important;
  filter: none !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  margin: 0 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  color: #3a2a05 !important;
  font-size: 13px !important;
  line-height: 1.7 !important;
}

#outer #main li.comment>ul.actions,
#outer #main div.comment>ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  margin: 10px 0 0 !important;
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
#outer #main li.comment .unread {
  display: inline-block !important;
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 10px !important;
  text-transform: none !important;
  letter-spacing: 0.05em !important;
  padding: 2px 8px !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied {
  display: inline-block !important;
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 10px !important;
  padding: 2px 8px !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .frozen,
#outer #main li.comment .frozen,
#outer #main .comment span.frozen {
  display: inline-block !important;
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px dotted #a07c14 !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.05em !important;
  padding: 2px 8px !important;
  vertical-align: middle !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"],
#outer #main .comment .actions input[type="checkbox"],
#outer #main li.comment input[type="checkbox"],
#outer #main .filters input[type="checkbox"],
#outer #main .filters input[type="radio"],
#outer #main #work-filters input[type="checkbox"],
#outer #main #work-filters input[type="radio"],
#outer #main #bookmark-filters input[type="checkbox"],
#outer #main #bookmark-filters input[type="radio"],
#outer #main #inbox-filters input[type="radio"] {
  appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 13px !important;
  height: 13px !important;
  min-width: 13px !important;
  min-height: 13px !important;
  max-width: 13px !important;
  max-height: 13px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}

#outer #main input[type="radio"],
#outer #main .filters input[type="radio"],
#outer #main #work-filters input[type="radio"],
#outer #main #bookmark-filters input[type="radio"],
#outer #main #inbox-filters input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked:after,
#outer #main .comment .actions input[type="checkbox"]:checked:after,
#outer #main li.comment input[type="checkbox"]:checked:after,
#outer #main .filters input[type="checkbox"]:checked:after,
#outer #main #work-filters input[type="checkbox"]:checked:after,
#outer #main #bookmark-filters input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 3px !important;
  width: 3px !important;
  height: 8px !important;
  background: transparent !important;
  border: solid #a07c14 !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
}

#outer #main input[type="radio"]:checked:after,
#outer #main .filters input[type="radio"]:checked:after,
#outer #main #work-filters input[type="radio"]:checked:after,
#outer #main #bookmark-filters input[type="radio"]:checked:after,
#outer #main #inbox-filters input[type="radio"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 2px !important;
  left: 2px !important;
  width: 7px !important;
  height: 7px !important;
  border: none !important;
  border-radius: 50% !important;
  background: #e0a800 !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  box-shadow: 0 0 0 2px #fffdf2,0 0 0 3px #a07c14 !important;
  outline: none !important;
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main .comment .actions label,
#outer #main li.comment .actions label,
#outer #main .filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  cursor: pointer !important;
}

#outer #main #inbox-filters .indicator,
#outer #main .filters .indicator {
  display: none !important;
}

#outer #main #inbox-filters label {
  color: #3a2a05 !important;
  cursor: pointer !important;
  display: inline-flex !important;
  align-items: center !important;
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
  background: #fffdf2 !important;
  background-image: none !important;
  border-color: #a07c14 !important;
  box-shadow: none !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form~p,
#outer #main .observe_textlength~span {
  color: #3a2a05 !important;
}

#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
}

#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos,
#outer #main p.kudos {
  background: #fffdf2 !important;
  border: 2px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 0 2px #fffdf2,inset 0 0 0 3px #a07c14,3px 3px 0 #3a2a05 !important;
  margin: 1.5em 0 !important;
  padding: 14px 16px !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 13px !important;
  line-height: 1.9 !important;
}

#outer #main p.kudos p {
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main p.kudos:before {
  content: "KUDOS" !important;
  display: block !important;
  margin-bottom: 8px !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 11px !important;
  font-weight: normal !important;
  letter-spacing: 0.15em !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited {
  color: #3a2a05 !important;
  text-decoration: none !important;
  border: none !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
}

#outer #main p.kudos a:hover,
#outer #main p.kudos a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  border: none !important;
  box-shadow: none !important;
  margin: 0 0.3em 0 0 !important;
  padding: 0 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 10px !important;
  line-height: 1.6 !important;
}

#outer #main dl.statistics .kudos,
#outer #main dl.statistics dt.kudos,
#outer #main dl.statistics dd.kudos,
#outer #main .statistics .kudos,
#outer #main .statistics dt.kudos,
#outer #main .statistics dd.kudos {
  position: static !important;
  background: transparent !important;
  background-image: none !important;
  border-width: 0 0 1px 0 !important;
  border-style: dotted !important;
  border-color: #a07c14 !important;
  box-shadow: none !important;
  min-height: 0 !important;
}

#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before,
#outer #main .statistics .kudos:before,
#outer #main .statistics dt.kudos:before,
#outer #main .statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main ul.chapter.actions {
  float: none !important;
  clear: both !important;
  display: flow-root !important;
  width: auto !important;
  text-align: right !important;
  margin: 0 0 1.75em !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 !important;
}

.pagination {
  text-align: center;
  margin: 20px 0 6px;
}

#outer #main .feedback .actions {
  text-align: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

.notice,
.comment_notice,
.kudos_notice,
.flash.notice {
  background: #fffdf2;
  color: #3a2a05;
  border: 1px solid #a07c14;
  border-radius: 0;
  box-shadow: 2px 2px 0 #3a2a05;
  padding: 10px 14px;
}

.caution,
.flash.caution {
  background: #fffdf2;
  color: #3a2a05;
  border: 2px solid #a07c14;
  border-radius: 0;
  box-shadow: inset 0 0 0 2px #fffdf2,inset 0 0 0 3px #a07c14,2px 2px 0 #3a2a05;
  padding: 12px 16px;
}

.error,
.comment_error,
.kudos_error,
.flash.error,
.flash.alert {
  background: #fffdf2;
  color: #3a2a05;
  border: 2px solid #a07c14;
  border-radius: 0;
  box-shadow: inset 0 0 0 2px #fffdf2,inset 0 0 0 3px #a07c14,3px 3px 0 #3a2a05;
  padding: 12px 16px;
  font-weight: bold;
}

#outer #main p.muted.notice {
  font-size: 12px !important;
  border-style: dotted !important;
  box-shadow: none !important;
}

#outer .announcement,
#outer .banner,
#outer #admin-banner,
#admin-banner {
  background: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 10px 14px !important;
}

#outer .announcement p,
#outer .announcement li,
#outer .banner p,
#admin-banner p {
  background: transparent !important;
  color: #3a2a05 !important;
}

#outer .flash:empty {
  display: none !important;
}

#outer .flash ul,
#outer .flash li,
#outer #main .error ul,
#outer #main .error li,
#outer #main .notice ul,
#outer #main .notice li,
#outer #main .caution ul,
#outer #main .caution li {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: inherit !important;
}

#modal,
#tos_prompt {
  background: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: 2px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 0 2px #fffdf2,inset 0 0 0 3px #a07c14,4px 4px 0 #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
}

#modal .content,
#modal .userstuff,
#modal p,
#modal li,
#tos_prompt .content,
#tos_prompt .userstuff,
#tos_prompt p,
#tos_prompt li {
  background: transparent !important;
  color: #3a2a05 !important;
}

#modal .heading,
#tos_prompt .heading {
  background: transparent !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-weight: normal !important;
}

#modal a,
#tos_prompt a {
  color: #3a2a05 !important;
}

#modal a:hover,
#modal a:focus,
#tos_prompt a:hover,
#tos_prompt a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#modal .footer {
  background: transparent !important;
  border-top: 1px dotted #a07c14 !important;
  box-shadow: none !important;
}

#modal .action,
#modal .actions a,
#modal input[type="submit"],
#modal button,
#tos_prompt .action,
#tos_prompt .actions a,
#tos_prompt input[type="submit"],
#tos_prompt button {
  appearance: none !important;
  display: inline-block !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  padding: 3px 14px !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer;
}

#modal .action:hover,
#modal .actions a:hover,
#modal input[type="submit"]:hover,
#modal button:hover,
#tos_prompt .action:hover,
#tos_prompt .actions a:hover,
#tos_prompt input[type="submit"]:hover,
#tos_prompt button:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer a.tag {
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer li:hover>a.tag {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #fffdf2;
  border-color: #a07c14;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: #e0a800;
  color: #3a2a05;
}

.autocomplete .dropdown,
#outer .autocomplete .dropdown {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

.autocomplete .dropdown p.notice,
#outer .autocomplete .dropdown p.notice {
  background: #fffdf2 !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  margin: 0 !important;
  padding: 4px 8px !important;
}

li.added.tag {
  background: #fffdf2;
  border: 1px solid #a07c14;
  border-radius: 7px;
  color: #3a2a05;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-size: 11px;
}

h4.viewed {
  background: transparent;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  background: transparent !important;
  border: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  display: block !important;
  background: transparent !important;
  color: #3a2a05 !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 3px 18px 3px 14px !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main ul.expandable.secondary li a:focus,
#outer #main #chapter_index li a:hover,
#outer #main #chapter_index li a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #main .secondary {
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  color: #3a2a05 !important;
}

#outer #main .listbox {
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 0 !important;
}

#outer #main .listbox .heading,
#outer #main .listbox>.heading {
  background: #e0a800 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0.05em !important;
  margin: 0 !important;
  padding: 4px 12px !important;
}

#outer #main .listbox .heading a,
#outer #main .listbox .heading a.tag {
  background: transparent !important;
  color: #3a2a05 !important;
}

#outer #main .listbox .heading a:hover,
#outer #main .listbox .heading a:focus {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
}

#outer #main .listbox .index {
  background: transparent !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 8px 12px !important;
}

#outer #main .listbox .actions {
  padding: 0 12px 10px !important;
}

#outer #main .listbox .index li,
#outer #main .listbox .index li:nth-child(odd),
#outer #main .listbox .index li:nth-child(even) {
  background: transparent !important;
}

th,
thead td {
  background: transparent;
  color: #3a2a05;
  border-bottom: 1px solid #a07c14;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif;
  font-size: 12px;
  font-weight: normal;
}

td {
  background: transparent;
  border-bottom: 1px dotted #a07c14;
}

#outer #main table {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
}

#outer #main tfoot td {
  background: transparent !important;
  border-top: 1px solid #a07c14 !important;
}

#main.filtered .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 3px 3px 0 #3a2a05 !important;
  padding: 14px 16px !important;
}

#outer #main #work-filters,
#outer #main #work-filters *,
#outer #main #bookmark-filters,
#outer #main #bookmark-filters *,
#outer #main.filtered .filters,
#outer #main.filtered .filters * {
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
}

#outer #main .filters dt,
#outer #main .filters dd,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .filters button.expander,
#outer #main #work-filters button.expander,
#outer #main #bookmark-filters button.expander,
#outer #main .filters button.expander:hover,
#outer #main .filters button.expander:focus,
#outer #main #work-filters button.expander:hover,
#outer #main #work-filters button.expander:focus,
#outer #main #bookmark-filters button.expander:hover,
#outer #main #bookmark-filters button.expander:focus {
  appearance: none !important;
  display: inline !important;
  width: auto !important;
  max-width: none !important;
  height: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: inherit !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-weight: inherit !important;
  font-style: inherit !important;
  letter-spacing: inherit !important;
  line-height: inherit !important;
  text-transform: none !important;
  text-align: left !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 0 !important;
  cursor: pointer !important;
}

#outer #main .filters input[type="text"],
#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"] {
  width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main .tox-tinymce {
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

#outer #main .tox .tox-menubar,
#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area {
  background: #fffdf2 !important;
  background-image: none !important;
  border-color: #a07c14 !important;
  box-shadow: none !important;
}

#outer #main .tox .tox-toolbar__group {
  border-color: #a07c14 !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border-radius: 0 !important;
  color: #3a2a05 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #3a2a05 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus,
#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main .tox .tox-tbtn:hover svg,
#outer #main .tox .tox-tbtn:focus svg,
#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg {
  fill: #3a2a05 !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #3a2a05 !important;
}

#outer #main dl.statistics,
#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: 1fr max-content !important;
  column-gap: 0 !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 6px 16px 8px !important;
  margin: 0 0 20px !important;
}

#outer #main dl.statistics dt,
#outer #main.stats-index dl.statistics dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 6px 0 5px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px dotted #a07c14 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.statistics dd,
#outer #main.stats-index dl.statistics dd {
  grid-column: 2 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 6px 0 5px 28px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px dotted #a07c14 !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 13px !important;
  line-height: 1.5 !important;
  text-align: right !important;
  white-space: nowrap !important;
}

#outer #main dl.statistics dt:last-of-type,
#outer #main dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main .statistics .index li {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px dotted #a07c14 !important;
  margin: 0 !important;
  padding: 8px 0 !important;
}

#outer #main #stat_chart {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  padding: 8px !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #main dl.index dt {
  background: transparent !important;
  border: none !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-weight: normal !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px dotted #a07c14 !important;
  margin: 0 0 8px !important;
  padding: 0 0 8px !important;
}

#outer #main a.rss,
#outer #main .rss a,
#outer #main .rss span {
  background: transparent !important;
  background-image: none !important;
  padding-left: 0 !important;
}

#outer #main .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main button.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main input.hidden:not(.narrow-shown):not([style*="display"]),
#outer #header .hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}

#outer #main .blurb h4.viewed.heading {
  display: block !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  background-image: none !important;
  text-align: left !important;
  font-size: 11px !important;
  line-height: 1.6 !important;
  min-height: 0 !important;
}

#outer #main .blurb h4.viewed.heading:before {
  content: none !important;
  display: none !important;
}

#outer #main .blurb h4.viewed.heading span {
  font-size: 11px !important;
}

#outer #main .blurb h4.heading .status {
  font-size: 12px !important;
}

#outer #main .autocomplete .dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer .autocomplete .dropdown ul li.selected,
#outer .autocomplete .dropdown ul li:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main .autocomplete .dropdown ul li.selected a,
#outer #main .autocomplete .dropdown ul li:hover a {
  color: #3a2a05 !important;
}

#outer #main .blurb .user.module .datetime,
#outer #main .blurb .own.user.module .datetime,
#outer #main .blurb .bookmark.module .datetime {
  position: static !important;
  display: inline-block !important;
  box-shadow: none !important;
  padding: 0 !important;
}

#outer #main li.comment .icon .icon,
#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  float: none !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main input:focus,
#outer #main button:focus,
#outer #main select:focus,
#outer #main textarea:focus,
#outer #main .actions input:focus,
#outer #main .actions a:focus,
#outer #main .action:focus,
#outer #main .navigation a:focus,
#outer #main .pagination a:focus {
  box-shadow: 0 0 0 2px #fffdf2,0 0 0 4px #a07c14 !important;
  outline: none !important;
}

#outer #header a:focus,
#outer #header input:focus {
  box-shadow: 0 0 0 2px #fffdf2,0 0 0 3px #a07c14 !important;
  outline: none !important;
}

#outer #main .character_counter,
#outer #main .character_counter .value,
#outer #main .footnote,
#outer #main .instructions {
  color: #3a2a05 !important;
}

#outer #main .blurb .tags a:hover,
#outer #main .blurb .tags a:focus,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a.tag:focus,
#outer #main .blurb h5.fandoms a:hover,
#outer #main .blurb h5.fandoms a:focus,
#outer #main dl.meta .tags a:hover,
#outer #main dl.meta .tags a:focus,
#outer #main dl.meta .tags a.tag:hover,
#outer #main dl.meta .tags a.tag:focus,
#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer .chapter .title a:hover,
#outer .chapter .title a:focus,
#outer .preface .title a:hover,
#outer .preface .title a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main #work-filters input[type="submit"],
#outer #main #work-filters .action,
#outer #main #bookmark-filters input[type="submit"],
#outer #main #bookmark-filters .action,
#outer #main.filtered .filters input[type="submit"],
#outer #main.filtered .filters .action {
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
}

#outer #main .pagination .current,
#outer #main .pagination a.current,
#outer #main .navigation .current {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main ul.work.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  list-style: none !important;
  margin: 0 0 24px !important;
  padding: 0 !important;
}

#outer #main ul.work.navigation.actions>li {
  position: relative !important;
  float: none !important;
  margin: 0 6px 6px 0 !important;
  padding: 0 !important;
}

#outer #main ul.work.navigation.actions form {
  display: inline !important;
  margin: 0 !important;
}

#outer #main li.download ul.expandable.secondary,
#outer #main li.chapter ul.expandable.secondary {
  position: absolute !important;
  z-index: 20 !important;
  min-width: 170px !important;
  margin: 4px 0 0 !important;
  list-style: none !important;
  padding: 4px 0 !important;
}

#outer #main li.comment>ul.actions,
#outer #main div.comment>ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  list-style: none !important;
  padding: 0 !important;
}

#outer #main li.comment>ul.actions>li,
#outer #main div.comment>ul.actions>li {
  float: none !important;
  margin: 0 6px 4px 0 !important;
  padding: 0 !important;
}

#outer #main #feedback>ul.actions,
#outer #main .feedback>ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: center !important;
  align-items: center !important;
  list-style: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

#outer #main #feedback>ul.actions>li,
#outer #main .feedback>ul.actions>li {
  float: none !important;
  margin: 0 4px !important;
}

#outer #main .pagination {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: center !important;
  align-items: center !important;
  list-style: none !important;
  padding: 0 !important;
}

#outer #main .pagination li {
  float: none !important;
  display: block !important;
  margin: 0 3px 4px !important;
}

#outer #main dl.meta {
  display: grid !important;
  grid-template-columns: max-content 1fr !important;
  column-gap: 16px !important;
}

#outer #main dl.meta>dt,
#outer #main dl.meta>dd {
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 0 5px !important;
  padding: 0 !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul li {
  display: inline !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dd.stats dl.stats {
  display: grid !important;
  grid-template-columns: max-content 1fr !important;
  column-gap: 12px !important;
  margin: 0 !important;
}

#outer #main dl.meta dd.stats dl.stats dt,
#outer #main dl.meta dd.stats dl.stats dd {
  display: block !important;
  float: none !important;
  margin: 0 !important;
}

#outer #header .primary>li,
#outer #header .user>li {
  position: relative !important;
}

#outer #footer ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 26px !important;
  list-style: none !important;
}

#outer #footer li.module {
  flex: 1 1 190px !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 0 16px !important;
  padding: 0 !important;
}

#outer #footer ul.menu {
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer ul.menu li {
  display: block !important;
  float: none !important;
  margin: 0 0 3px !important;
  padding: 0 !important;
  font-size: 12px !important;
  line-height: 1.5 !important;
}

#outer #footer form.button_to {
  display: inline-block !important;
  margin: 0 0 4px !important;
}

#outer #dashboard .heading,
#outer #dashboard h4.heading,
#outer #dashboard h4.landmark.heading {
  opacity: 1 !important;
  height: auto !important;
  line-height: 1.4 !important;
  clear: none !important;
}

#outer #main.dashboard {
  max-width: none !important;
  margin: 28px 0 34px !important;
}

#outer #main {
  padding: 44px 4% 46px !important;
}

#outer #header .menu a,
#outer #dashboard ul.navigation.actions li a,
#outer #dashboard ul.navigation.actions li .current,
#outer #main #chapter_index li a,
#outer #main li.download ul.expandable.secondary li a {
  position: relative !important;
  padding-left: 34px !important;
}

#outer #main ul.work.navigation.actions>li>a,
#outer #main ul.actions li[id^="add_comment_reply_link_"]>a,
#outer #main ul.actions li[id^="edit_comment_link_"]>a,
#outer #main ul.actions li[id^="delete_comment_link_"]>a,
#outer #main ul.actions li[id^="tag_comment_as_spam_link_"]>a,
#outer #main ul.actions li[id^="block_link_"]>a,
#outer #main ul.actions li[id^="review_comment_link_"]>a,
#outer #main ul.actions li[id^="freeze_comment_link_"]>a,
#outer #main ul.actions li[id^="hide_comment_link_"]>a {
  position: relative !important;
  padding-left: 30px !important;
}

#outer #main .flash.kudos_notice,
#outer #main .flash.comment_notice,
#outer #main .flash.kudos_error,
#outer #main .flash.comment_error {
  position: relative !important;
  padding-left: 38px !important;
}

#outer #header .menu a[href$="/works"]:before,
#outer #dashboard ul.navigation.actions li a:before,
#outer #dashboard ul.navigation.actions li a[href$="/works"]:before,
#outer #main ul.work.navigation.actions li.chapter.entire>a:before,
#outer #main #chapter_index li a:before,
#outer #dashboard ul.navigation.actions li:first-child>a:before,
#outer #header #greeting>.menu>li:first-child>a:before,
#outer #header .menu a[href$="/collections"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/collections"]:before,
#outer #main ul.work.navigation.actions li.chapter.bychapter>a:before,
#outer #header .menu a[href*="/skins"]:before,
#outer #dashboard ul.navigation.actions li a[href*="/skins"]:before,
#outer #header .menu a[href$="/works/drafts"]:before,
#outer #header .menu a[href$="/drafts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/works/drafts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/drafts"]:before,
#outer #header .menu a[href$="/series"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/series"]:before,
#outer #header .menu a[href$="/inbox"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/inbox"]:before,
#outer #header .menu a[href$="/subscriptions"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/subscriptions"]:before,
#outer #header .menu a[href$="/signups"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/signups"]:before,
#outer #header .menu a[href$="/assignments"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/assignments"]:before,
#outer #header .menu a[href$="/claims"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/claims"]:before,
#outer #header .menu a[href$="/related_works"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/related_works"]:before,
#outer #header .menu a[href$="/gifts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/gifts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/profile"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/pseuds"]:before,
#outer #main .flash.kudos_notice:before,
#outer #main .flash.comment_notice:before,
#outer #header .menu a[href$="/bookmarks"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/bookmarks"]:before,
#outer #main ul.work.navigation.actions li.bookmark>a:before,
#outer #header .menu a[href$="/readings"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/readings"]:before,
#outer #header .menu a[href$="/preferences"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/preferences"]:before,
#outer #main ul.work.navigation.actions li.reindex>a:before,
#outer #main ul.work.navigation.actions li.style>a:before,
#outer #dashboard ul.navigation.actions li .current:before,
#outer #main ul.work.navigation.actions li.mark>a:before,
#outer #main ul.actions li[id^="review_comment_link_"]>a:before,
#outer #main ul.actions li[id^="freeze_comment_link_"]>a:before,
#outer #header .menu a[href="/works/new"]:before,
#outer #main ul.work.navigation.actions li.edit>a:before,
#outer #main ul.actions li[id^="edit_comment_link_"]>a:before,
#outer #header .menu a[href*="import"]:before,
#outer #main ul.work.navigation.actions li.download>a:before,
#outer #main li.download ul.expandable.secondary li a:before,
#outer #dashboard ul.navigation.actions li a[href$="/stats"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/creatorships"]:before,
#outer #main ul.work.navigation.actions li.share>a:before,
#outer #main ul.work.navigation.actions li.add>a:before,
#outer #main ul.work.navigation.actions li.comments>a:before,
#outer #main ul.actions li[id^="add_comment_reply_link_"]>a:before,
#outer #main ul.actions li[id^="delete_comment_link_"]>a:before,
#outer #main ul.actions li[id^="tag_comment_as_spam_link_"]>a:before,
#outer #main ul.actions li[id^="block_link_"]>a:before,
#outer #main ul.actions li[id^="hide_comment_link_"]>a:before,
#outer #main .flash.kudos_error:before,
#outer #main .flash.comment_error:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
}

#outer #header .menu a[href$="/works"]:before,
#outer #dashboard ul.navigation.actions li a:before,
#outer #dashboard ul.navigation.actions li a[href$="/works"]:before,
#outer #main ul.work.navigation.actions li.chapter.entire>a:before,
#outer #main #chapter_index li a:before {
  box-shadow: 3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,3px 3px,12px 3px,13px 3px,3px 4px,12px 4px,14px 4px,3px 5px,12px 5px,13px 5px,14px 5px,15px 5px,3px 6px,15px 6px,3px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,15px 7px,3px 8px,15px 8px,3px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,15px 9px,3px 10px,15px 10px,3px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,15px 11px,3px 12px,15px 12px,3px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,15px 13px,3px 14px,15px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li:first-child>a:before,
#outer #header #greeting>.menu>li:first-child>a:before {
  box-shadow: 3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,3px 3px,14px 3px,3px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,14px 4px,3px 5px,5px 5px,12px 5px,14px 5px,3px 6px,5px 6px,12px 6px,14px 6px,3px 7px,5px 7px,12px 7px,14px 7px,3px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,14px 8px,3px 9px,14px 9px,3px 10px,7px 10px,8px 10px,9px 10px,10px 10px,14px 10px,3px 11px,14px 11px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,4px 13px,13px 13px,4px 14px,13px 14px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px !important;
}

#outer #header .menu a[href$="/collections"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/collections"]:before,
#outer #main ul.work.navigation.actions li.chapter.bychapter>a:before {
  box-shadow: 3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,3px 4px,7px 4px,3px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,3px 7px,15px 7px,3px 8px,15px 8px,3px 9px,15px 9px,3px 10px,15px 10px,3px 11px,15px 11px,3px 12px,15px 12px,3px 13px,15px 13px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #header .menu a[href*="/skins"]:before,
#outer #dashboard ul.navigation.actions li a[href*="/skins"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,2px 4px,3px 4px,4px 4px,5px 4px,8px 4px,9px 4px,12px 4px,13px 4px,14px 4px,15px 4px,2px 5px,3px 5px,4px 5px,5px 5px,8px 5px,9px 5px,12px 5px,13px 5px,14px 5px,15px 5px,2px 6px,3px 6px,6px 6px,7px 6px,10px 6px,11px 6px,14px 6px,15px 6px,2px 7px,3px 7px,6px 7px,7px 7px,10px 7px,11px 7px,14px 7px,15px 7px,2px 8px,3px 8px,4px 8px,5px 8px,8px 8px,9px 8px,12px 8px,13px 8px,14px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,8px 9px,9px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,3px 10px,6px 10px,7px 10px,10px 10px,11px 10px,14px 10px,15px 10px,2px 11px,3px 11px,6px 11px,7px 11px,10px 11px,11px 11px,14px 11px,15px 11px,2px 12px,3px 12px,4px 12px,5px 12px,8px 12px,9px 12px,12px 12px,13px 12px,14px 12px,15px 12px,2px 13px,3px 13px,4px 13px,5px 13px,8px 13px,9px 13px,12px 13px,13px 13px,14px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #header .menu a[href$="/works/drafts"]:before,
#outer #header .menu a[href$="/drafts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/works/drafts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/drafts"]:before {
  box-shadow: 3px 2px,4px 2px,6px 2px,7px 2px,9px 2px,10px 2px,12px 2px,13px 2px,15px 2px,3px 3px,15px 3px,3px 4px,15px 4px,3px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,15px 6px,3px 7px,15px 7px,3px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,15px 9px,3px 10px,15px 10px,3px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,15px 12px,3px 13px,15px 13px,3px 15px,4px 15px,6px 15px,7px 15px,9px 15px,10px 15px,12px 15px,13px 15px,15px 15px !important;
}

#outer #header .menu a[href$="/series"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/series"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,7px 2px,8px 2px,9px 2px,10px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,5px 3px,7px 3px,10px 3px,12px 3px,15px 3px,2px 4px,5px 4px,7px 4px,10px 4px,12px 4px,15px 4px,2px 5px,3px 5px,4px 5px,5px 5px,7px 5px,8px 5px,9px 5px,10px 5px,12px 5px,13px 5px,14px 5px,15px 5px,2px 6px,5px 6px,7px 6px,10px 6px,12px 6px,15px 6px,2px 7px,5px 7px,7px 7px,10px 7px,12px 7px,15px 7px,2px 8px,5px 8px,7px 8px,10px 8px,12px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,7px 9px,8px 9px,9px 9px,10px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,5px 10px,7px 10px,10px 10px,12px 10px,15px 10px,2px 11px,5px 11px,7px 11px,10px 11px,12px 11px,15px 11px,2px 12px,5px 12px,7px 12px,10px 12px,12px 12px,15px 12px,2px 13px,3px 13px,4px 13px,5px 13px,7px 13px,8px 13px,9px 13px,10px 13px,12px 13px,13px 13px,14px 13px,15px 13px,1px 14px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px !important;
}

#outer #header .menu a[href$="/inbox"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/inbox"]:before {
  box-shadow: 5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,5px 3px,6px 3px,15px 3px,16px 3px,5px 4px,7px 4px,14px 4px,16px 4px,5px 5px,8px 5px,13px 5px,16px 5px,5px 6px,9px 6px,12px 6px,16px 6px,5px 7px,10px 7px,11px 7px,16px 7px,1px 8px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,16px 8px,1px 9px,2px 9px,11px 9px,12px 9px,16px 9px,1px 10px,3px 10px,10px 10px,12px 10px,16px 10px,1px 11px,4px 11px,9px 11px,12px 11px,13px 11px,14px 11px,15px 11px,16px 11px,1px 12px,5px 12px,8px 12px,12px 12px,1px 13px,6px 13px,7px 13px,12px 13px,1px 14px,12px 14px,1px 15px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px !important;
}

#outer #header .menu a[href$="/subscriptions"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/subscriptions"]:before {
  box-shadow: 8px 2px,9px 2px,7px 3px,8px 3px,9px 3px,10px 3px,6px 4px,7px 4px,10px 4px,11px 4px,6px 5px,11px 5px,5px 6px,12px 6px,5px 7px,12px 7px,4px 8px,13px 8px,4px 9px,13px 9px,3px 10px,14px 10px,3px 11px,14px 11px,2px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,7px 14px,8px 14px,9px 14px,10px 14px,8px 15px,9px 15px !important;
}

#outer #header .menu a[href$="/signups"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/signups"]:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,3px 4px,6px 4px,7px 4px,8px 4px,9px 4px,15px 4px,3px 5px,15px 5px,3px 6px,12px 6px,13px 6px,15px 6px,3px 7px,11px 7px,12px 7px,15px 7px,3px 8px,10px 8px,11px 8px,15px 8px,3px 9px,9px 9px,10px 9px,15px 9px,3px 10px,5px 10px,6px 10px,8px 10px,9px 10px,15px 10px,3px 11px,6px 11px,7px 11px,8px 11px,15px 11px,3px 12px,7px 12px,8px 12px,15px 12px,3px 13px,15px 13px,3px 14px,15px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #header .menu a[href$="/assignments"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/assignments"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,15px 3px,2px 4px,4px 4px,5px 4px,6px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,15px 4px,2px 5px,4px 5px,6px 5px,15px 5px,2px 6px,4px 6px,5px 6px,6px 6px,15px 6px,2px 7px,15px 7px,2px 8px,4px 8px,5px 8px,6px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,15px 8px,2px 9px,4px 9px,6px 9px,15px 9px,2px 10px,4px 10px,5px 10px,6px 10px,15px 10px,2px 11px,15px 11px,2px 12px,4px 12px,5px 12px,6px 12px,8px 12px,9px 12px,10px 12px,11px 12px,15px 12px,2px 13px,4px 13px,6px 13px,15px 13px,2px 14px,4px 14px,5px 14px,6px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #header .menu a[href$="/claims"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/claims"]:before {
  box-shadow: 4px 1px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,4px 8px,5px 8px,6px 8px,4px 9px,4px 10px,4px 11px,4px 12px,4px 13px,4px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px !important;
}

#outer #header .menu a[href$="/related_works"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/related_works"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,2px 3px,6px 3px,2px 4px,6px 4px,2px 5px,3px 5px,4px 5px,5px 5px,6px 5px,4px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,15px 7px,4px 8px,10px 8px,15px 8px,4px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,4px 10px,4px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px,15px 11px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,15px 12px,10px 13px,15px 13px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #header .menu a[href$="/gifts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/gifts"]:before {
  box-shadow: 5px 2px,6px 2px,11px 2px,12px 2px,4px 3px,7px 3px,10px 3px,13px 3px,4px 4px,8px 4px,9px 4px,13px 4px,5px 5px,6px 5px,8px 5px,9px 5px,11px 5px,12px 5px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,2px 7px,8px 7px,9px 7px,15px 7px,2px 8px,8px 8px,9px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,8px 10px,9px 10px,15px 10px,2px 11px,8px 11px,9px 11px,15px 11px,2px 12px,8px 12px,9px 12px,15px 12px,2px 13px,8px 13px,9px 13px,15px 13px,2px 14px,8px 14px,9px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/profile"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/pseuds"]:before,
#outer #main .flash.kudos_notice:before,
#outer #main .flash.comment_notice:before {
  box-shadow: 1px 2px,2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,1px 3px,16px 3px,1px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,16px 4px,1px 5px,3px 5px,14px 5px,16px 5px,1px 6px,3px 6px,5px 6px,6px 6px,11px 6px,12px 6px,14px 6px,16px 6px,1px 7px,3px 7px,5px 7px,6px 7px,11px 7px,12px 7px,14px 7px,16px 7px,1px 8px,3px 8px,14px 8px,16px 8px,1px 9px,3px 9px,6px 9px,11px 9px,14px 9px,16px 9px,1px 10px,3px 10px,7px 10px,8px 10px,9px 10px,10px 10px,14px 10px,16px 10px,1px 11px,3px 11px,14px 11px,16px 11px,1px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,16px 12px,1px 13px,16px 13px,1px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,16px 14px,1px 15px,16px 15px,1px 16px,2px 16px,3px 16px,4px 16px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px !important;
}

#outer #header .menu a[href$="/bookmarks"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/bookmarks"]:before,
#outer #main ul.work.navigation.actions li.bookmark>a:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,4px 3px,13px 3px,4px 4px,13px 4px,4px 5px,13px 5px,4px 6px,13px 6px,4px 7px,13px 7px,4px 8px,13px 8px,4px 9px,13px 9px,4px 10px,8px 10px,9px 10px,13px 10px,4px 11px,7px 11px,10px 11px,13px 11px,4px 12px,6px 12px,11px 12px,13px 12px,4px 13px,5px 13px,12px 13px,13px 13px,4px 14px,13px 14px !important;
}

#outer #header .menu a[href$="/readings"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/readings"]:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,7px 3px,8px 3px,9px 3px,10px 3px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,4px 5px,5px 5px,12px 5px,13px 5px,3px 6px,4px 6px,13px 6px,14px 6px,3px 7px,8px 7px,14px 7px,2px 8px,8px 8px,15px 8px,2px 9px,8px 9px,9px 9px,10px 9px,11px 9px,15px 9px,3px 10px,14px 10px,3px 11px,4px 11px,13px 11px,14px 11px,4px 12px,5px 12px,12px 12px,13px 12px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,10px 13px,11px 13px,12px 13px,7px 14px,8px 14px,9px 14px,10px 14px,7px 15px,8px 15px,9px 15px,10px 15px !important;
}

#outer #header .menu a[href$="/preferences"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/preferences"]:before,
#outer #main ul.work.navigation.actions li.reindex>a:before,
#outer #main ul.work.navigation.actions li.style>a:before {
  box-shadow: 5px 3px,6px 3px,2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,5px 5px,6px 5px,11px 8px,12px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,11px 10px,12px 10px,8px 13px,9px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,8px 15px,9px 15px !important;
}

#outer #dashboard ul.navigation.actions li .current:before,
#outer #main ul.work.navigation.actions li.mark>a:before,
#outer #main ul.actions li[id^="review_comment_link_"]>a:before,
#outer #main ul.actions li[id^="freeze_comment_link_"]>a:before {
  box-shadow: 13px 3px,14px 3px,12px 4px,13px 4px,14px 4px,11px 5px,12px 5px,13px 5px,10px 6px,11px 6px,12px 6px,3px 7px,4px 7px,9px 7px,10px 7px,11px 7px,3px 8px,4px 8px,5px 8px,8px 8px,9px 8px,10px 8px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,5px 10px,6px 10px,7px 10px,8px 10px,6px 11px,7px 11px !important;
}

#outer #header .menu a[href="/works/new"]:before,
#outer #main ul.work.navigation.actions li.edit>a:before,
#outer #main ul.actions li[id^="edit_comment_link_"]>a:before {
  box-shadow: 11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,9px 4px,10px 4px,12px 4px,13px 4px,8px 5px,9px 5px,11px 5px,12px 5px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,3px 11px,4px 11px,5px 11px,6px 11px,3px 12px,4px 12px,5px 12px,3px 13px,4px 13px,3px 14px !important;
}

#outer #header .menu a[href*="import"]:before,
#outer #main ul.work.navigation.actions li.download>a:before,
#outer #main li.download ul.expandable.secondary li a:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,7px 3px,8px 3px,9px 3px,10px 3px,15px 3px,2px 4px,7px 4px,10px 4px,15px 4px,2px 5px,7px 5px,10px 5px,15px 5px,2px 6px,7px 6px,10px 6px,15px 6px,2px 7px,7px 7px,8px 7px,9px 7px,10px 7px,15px 7px,2px 8px,15px 8px,2px 9px,15px 9px,2px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,15px 10px,2px 11px,5px 11px,12px 11px,15px 11px,2px 12px,5px 12px,12px 12px,15px 12px,2px 13px,5px 13px,12px 13px,15px 13px,2px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/stats"]:before {
  box-shadow: 2px 2px,2px 3px,2px 4px,10px 4px,11px 4px,2px 5px,10px 5px,11px 5px,2px 6px,6px 6px,7px 6px,10px 6px,11px 6px,2px 7px,6px 7px,7px 7px,10px 7px,11px 7px,2px 8px,6px 8px,7px 8px,10px 8px,11px 8px,14px 8px,15px 8px,2px 9px,6px 9px,7px 9px,10px 9px,11px 9px,14px 9px,15px 9px,2px 10px,4px 10px,5px 10px,7px 10px,8px 10px,10px 10px,11px 10px,14px 10px,15px 10px,2px 11px,4px 11px,5px 11px,7px 11px,8px 11px,10px 11px,11px 11px,14px 11px,15px 11px,2px 12px,4px 12px,5px 12px,7px 12px,8px 12px,10px 12px,11px 12px,14px 12px,15px 12px,2px 13px,4px 13px,5px 13px,7px 13px,8px 13px,10px 13px,11px 13px,14px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/creatorships"]:before,
#outer #main ul.work.navigation.actions li.share>a:before {
  box-shadow: 7px 2px,8px 2px,6px 3px,9px 3px,6px 4px,9px 4px,6px 5px,9px 5px,6px 6px,9px 6px,6px 7px,9px 7px,10px 7px,11px 7px,6px 8px,9px 8px,12px 8px,13px 8px,6px 9px,9px 9px,12px 9px,14px 9px,3px 10px,4px 10px,6px 10px,13px 10px,15px 10px,2px 11px,5px 11px,6px 11px,14px 11px,2px 12px,14px 12px,3px 13px,14px 13px,3px 14px,13px 14px,4px 15px,12px 15px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px !important;
}

#outer #main ul.work.navigation.actions li.add>a:before {
  box-shadow: 7px 3px,8px 3px,9px 3px,10px 3px,7px 4px,8px 4px,9px 4px,10px 4px,7px 5px,8px 5px,9px 5px,10px 5px,7px 6px,8px 6px,9px 6px,10px 6px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,7px 11px,8px 11px,9px 11px,10px 11px,7px 12px,8px 12px,9px 12px,10px 12px,7px 13px,8px 13px,9px 13px,10px 13px,7px 14px,8px 14px,9px 14px,10px 14px !important;
}

#outer #main ul.work.navigation.actions li.comments>a:before,
#outer #main ul.actions li[id^="add_comment_reply_link_"]>a:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,3px 3px,14px 3px,3px 4px,14px 4px,3px 5px,14px 5px,3px 6px,14px 6px,3px 7px,14px 7px,3px 8px,14px 8px,3px 9px,4px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,4px 10px,7px 10px,5px 11px,7px 11px,5px 12px,6px 12px !important;
}

#outer #main ul.actions li[id^="delete_comment_link_"]>a:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,6px 3px,11px 3px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,4px 8px,6px 8px,8px 8px,9px 8px,11px 8px,13px 8px,4px 9px,6px 9px,8px 9px,9px 9px,11px 9px,13px 9px,4px 10px,6px 10px,8px 10px,9px 10px,11px 10px,13px 10px,4px 11px,6px 11px,8px 11px,9px 11px,11px 11px,13px 11px,4px 12px,6px 12px,8px 12px,9px 12px,11px 12px,13px 12px,4px 13px,6px 13px,8px 13px,9px 13px,11px 13px,13px 13px,4px 14px,6px 14px,8px 14px,9px 14px,11px 14px,13px 14px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px !important;
}

#outer #main ul.actions li[id^="tag_comment_as_spam_link_"]>a:before,
#outer #main ul.actions li[id^="block_link_"]>a:before,
#outer #main ul.actions li[id^="hide_comment_link_"]>a:before {
  box-shadow: 8px 2px,9px 2px,8px 3px,9px 3px,7px 4px,10px 4px,7px 5px,10px 5px,6px 6px,8px 6px,9px 6px,11px 6px,6px 7px,8px 7px,9px 7px,11px 7px,5px 8px,8px 8px,9px 8px,12px 8px,5px 9px,8px 9px,9px 9px,12px 9px,4px 10px,8px 10px,9px 10px,13px 10px,4px 11px,8px 11px,9px 11px,13px 11px,3px 12px,14px 12px,3px 13px,8px 13px,9px 13px,14px 13px,2px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #main .flash.kudos_error:before,
#outer #main .flash.comment_error:before {
  box-shadow: 14px 1px,13px 2px,15px 2px,12px 3px,13px 3px,11px 4px,12px 4px,9px 5px,10px 5px,11px 5px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,2px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,2px 11px,3px 11px,4px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,2px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,3px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px !important;
}

#outer #header .menu a[href$="/tags"]:before,
#outer #header .menu a[href$="/tags/search"]:before,
#outer #header .menu a[href$="/wrangling_guidelines"]:before,
#outer #main ul.navigation.actions>li>a[href*="/tag_sets"]:before,
#outer #header .menu a[href$="/people/search"]:before,
#outer #main ul.navigation.actions>li>a[href*="/participants"]:before,
#outer #header .menu a[href="/works/new"]:before,
#outer #header .menu a[href$="/works/new"]:before,
#outer #main ul.navigation.actions>li>a[href$="/works/new"]:before,
#outer #header .menu a[href*="import"]:before,
#outer #main ul.navigation.actions>li>a[href*="import"]:before,
#outer #header .menu a[href="/media"]:before,
#outer #header .menu a[href$="/fandoms"]:before,
#outer #main #user-works>h3.heading:before,
#outer #main ul.navigation.actions>li>form.ajax-create-destroy:before,
#outer #main ul.navigation.actions>li>a[href*="/blocked/users"]:before,
#outer #main ul.actions li[id^="block_link_"]>a:before,
#outer #main ul.navigation.actions>li>a[href*="/muted/users"]:before,
#outer #header .menu a[href$="/works/search"]:before,
#outer #header .menu a[href$="/bookmarks/search"]:before,
#outer #main #user-bookmarks>h3.heading:before,
#outer #main #user-series>h3.heading:before,
#outer #header .menu a[href="/about"]:before,
#outer #header .menu a[href$="/admin_posts"]:before,
#outer #header .menu a[href$="/faq"]:before,
#outer #header .menu a[href$="/donate"]:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
}

#outer #header .menu a[href$="/tags"]:before,
#outer #header .menu a[href$="/tags/search"]:before,
#outer #header .menu a[href$="/wrangling_guidelines"]:before,
#outer #main ul.navigation.actions>li>a[href*="/tag_sets"]:before {
  box-shadow: 4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,3px 4px,16px 4px,2px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,16px 5px,2px 6px,4px 6px,5px 6px,16px 6px,2px 7px,4px 7px,5px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,16px 7px,2px 8px,4px 8px,5px 8px,16px 8px,2px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,16px 9px,3px 10px,16px 10px,4px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px,15px 11px !important;
}

#outer #header .menu a[href$="/people/search"]:before,
#outer #main ul.navigation.actions>li>a[href*="/participants"]:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,6px 3px,11px 3px,6px 4px,11px 4px,6px 5px,11px 5px,7px 6px,8px 6px,9px 6px,10px 6px,7px 8px,8px 8px,9px 8px,10px 8px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,3px 10px,4px 10px,5px 10px,12px 10px,13px 10px,14px 10px,2px 11px,3px 11px,14px 11px,15px 11px,2px 12px,15px 12px,2px 13px,15px 13px,2px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #header .menu a[href="/works/new"]:before,
#outer #header .menu a[href$="/works/new"]:before,
#outer #main ul.navigation.actions>li>a[href$="/works/new"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,12px 2px,13px 2px,14px 2px,2px 3px,9px 3px,12px 3px,13px 3px,14px 3px,2px 4px,9px 4px,12px 4px,13px 4px,14px 4px,2px 5px,9px 5px,12px 5px,14px 5px,2px 6px,9px 6px,12px 6px,14px 6px,2px 7px,9px 7px,12px 7px,14px 7px,2px 8px,9px 8px,12px 8px,14px 8px,2px 9px,9px 9px,12px 9px,14px 9px,2px 10px,9px 10px,12px 10px,14px 10px,2px 11px,9px 11px,12px 11px,14px 11px,2px 12px,9px 12px,12px 12px,14px 12px,2px 13px,9px 13px,12px 13px,13px 13px,14px 13px,2px 14px,9px 14px,13px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px !important;
}

#outer #header .menu a[href*="import"]:before,
#outer #main ul.navigation.actions>li>a[href*="import"]:before {
  box-shadow: 8px 1px,9px 1px,8px 2px,9px 2px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,7px 5px,8px 5px,9px 5px,10px 5px,8px 6px,9px 6px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,2px 9px,15px 9px,2px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,3px 11px,14px 11px,3px 12px,14px 12px,3px 13px,14px 13px,3px 14px,14px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px !important;
}

#outer #header .menu a[href="/media"]:before,
#outer #header .menu a[href$="/fandoms"]:before {
  box-shadow: 7px 1px,8px 1px,9px 1px,10px 1px,5px 2px,6px 2px,7px 2px,10px 2px,11px 2px,12px 2px,3px 3px,4px 3px,5px 3px,6px 3px,11px 3px,12px 3px,13px 3px,14px 3px,3px 4px,6px 4px,11px 4px,14px 4px,2px 5px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,2px 6px,5px 6px,12px 6px,15px 6px,1px 7px,2px 7px,5px 7px,12px 7px,15px 7px,16px 7px,1px 8px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,16px 8px,1px 9px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,16px 9px,1px 10px,2px 10px,5px 10px,12px 10px,15px 10px,16px 10px,2px 11px,5px 11px,12px 11px,15px 11px,2px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,3px 13px,6px 13px,11px 13px,14px 13px,3px 14px,4px 14px,5px 14px,6px 14px,11px 14px,12px 14px,13px 14px,14px 14px,5px 15px,6px 15px,7px 15px,10px 15px,11px 15px,12px 15px,7px 16px,8px 16px,9px 16px,10px 16px !important;
}

#outer #main #user-works>h3.heading:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,7px 3px,16px 3px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,16px 4px,4px 5px,12px 5px,16px 5px,4px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,1px 7px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,12px 7px,1px 8px,9px 8px,12px 8px,1px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,12px 9px,1px 10px,9px 10px,10px 10px,11px 10px,12px 10px,1px 11px,3px 11px,4px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,1px 12px,9px 12px,1px 13px,3px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,1px 14px,9px 14px,1px 15px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px !important;
}

#outer #main ul.navigation.actions>li>form.ajax-create-destroy:before {
  box-shadow: 5px 2px,6px 2px,4px 3px,5px 3px,6px 3px,7px 3px,3px 4px,4px 4px,7px 4px,8px 4px,3px 5px,8px 5px,2px 6px,9px 6px,2px 7px,9px 7px,1px 8px,10px 8px,1px 9px,10px 9px,1px 10px,2px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,4px 11px,5px 11px,6px 11px,7px 11px,13px 11px,14px 11px,5px 12px,6px 12px,13px 12px,14px 12px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,16px 13px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px,13px 15px,14px 15px,13px 16px,14px 16px !important;
}

#outer #main ul.navigation.actions>li>a[href*="/blocked/users"]:before,
#outer #main ul.actions li[id^="block_link_"]>a:before {
  box-shadow: 7px 1px,8px 1px,9px 1px,10px 1px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,3px 4px,4px 4px,5px 4px,12px 4px,13px 4px,14px 4px,2px 5px,3px 5px,4px 5px,5px 5px,6px 5px,13px 5px,14px 5px,15px 5px,2px 6px,3px 6px,5px 6px,6px 6px,7px 6px,14px 6px,15px 6px,1px 7px,2px 7px,3px 7px,6px 7px,7px 7px,8px 7px,14px 7px,15px 7px,16px 7px,1px 8px,2px 8px,7px 8px,8px 8px,9px 8px,15px 8px,16px 8px,1px 9px,2px 9px,8px 9px,9px 9px,10px 9px,15px 9px,16px 9px,1px 10px,2px 10px,3px 10px,9px 10px,10px 10px,11px 10px,14px 10px,15px 10px,16px 10px,2px 11px,3px 11px,10px 11px,11px 11px,12px 11px,14px 11px,15px 11px,2px 12px,3px 12px,4px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,3px 13px,4px 13px,5px 13px,12px 13px,13px 13px,14px 13px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,7px 16px,8px 16px,9px 16px,10px 16px !important;
}

#outer #main ul.navigation.actions>li>a[href*="/muted/users"]:before {
  box-shadow: 9px 4px,8px 5px,9px 5px,7px 6px,8px 6px,9px 6px,11px 6px,12px 6px,15px 6px,16px 6px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,12px 7px,13px 7px,14px 7px,15px 7px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,13px 8px,14px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,11px 10px,12px 10px,15px 10px,16px 10px,7px 11px,8px 11px,9px 11px,8px 12px,9px 12px,9px 13px !important;
}

#outer #header .menu a[href$="/works/search"]:before {
  box-shadow: 3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,3px 3px,12px 3px,13px 3px,3px 4px,12px 4px,14px 4px,3px 5px,12px 5px,13px 5px,14px 5px,15px 5px,3px 6px,15px 6px,3px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,15px 7px,3px 8px,15px 8px,3px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,15px 9px,3px 10px,15px 10px,3px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,15px 11px,3px 12px,15px 12px,3px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,15px 13px,3px 14px,15px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #header .menu a[href$="/bookmarks/search"]:before,
#outer #main #user-bookmarks>h3.heading:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,4px 3px,13px 3px,4px 4px,13px 4px,4px 5px,13px 5px,4px 6px,13px 6px,4px 7px,13px 7px,4px 8px,13px 8px,4px 9px,13px 9px,4px 10px,8px 10px,9px 10px,13px 10px,4px 11px,7px 11px,10px 11px,13px 11px,4px 12px,6px 12px,11px 12px,13px 12px,4px 13px,5px 13px,12px 13px,13px 13px,4px 14px,13px 14px !important;
}

#outer #main #user-series>h3.heading:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,7px 2px,8px 2px,9px 2px,10px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,5px 3px,7px 3px,10px 3px,12px 3px,15px 3px,2px 4px,5px 4px,7px 4px,10px 4px,12px 4px,15px 4px,2px 5px,3px 5px,4px 5px,5px 5px,7px 5px,8px 5px,9px 5px,10px 5px,12px 5px,13px 5px,14px 5px,15px 5px,2px 6px,5px 6px,7px 6px,10px 6px,12px 6px,15px 6px,2px 7px,5px 7px,7px 7px,10px 7px,12px 7px,15px 7px,2px 8px,5px 8px,7px 8px,10px 8px,12px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,7px 9px,8px 9px,9px 9px,10px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,5px 10px,7px 10px,10px 10px,12px 10px,15px 10px,2px 11px,5px 11px,7px 11px,10px 11px,12px 11px,15px 11px,2px 12px,5px 12px,7px 12px,10px 12px,12px 12px,15px 12px,2px 13px,3px 13px,4px 13px,5px 13px,7px 13px,8px 13px,9px 13px,10px 13px,12px 13px,13px 13px,14px 13px,15px 13px,1px 14px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px !important;
}

#outer #header .menu a[href="/about"]:before {
  box-shadow: 1px 2px,2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,1px 3px,16px 3px,1px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,16px 4px,1px 5px,3px 5px,14px 5px,16px 5px,1px 6px,3px 6px,5px 6px,6px 6px,11px 6px,12px 6px,14px 6px,16px 6px,1px 7px,3px 7px,5px 7px,6px 7px,11px 7px,12px 7px,14px 7px,16px 7px,1px 8px,3px 8px,14px 8px,16px 8px,1px 9px,3px 9px,6px 9px,11px 9px,14px 9px,16px 9px,1px 10px,3px 10px,7px 10px,8px 10px,9px 10px,10px 10px,14px 10px,16px 10px,1px 11px,3px 11px,14px 11px,16px 11px,1px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,16px 12px,1px 13px,16px 13px,1px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,16px 14px,1px 15px,16px 15px,1px 16px,2px 16px,3px 16px,4px 16px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px !important;
}

#outer #header .menu a[href$="/admin_posts"]:before {
  box-shadow: 3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,3px 4px,14px 4px,3px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,14px 5px,3px 6px,14px 6px,3px 7px,5px 7px,6px 7px,7px 7px,9px 7px,10px 7px,11px 7px,12px 7px,14px 7px,3px 8px,5px 8px,6px 8px,7px 8px,9px 8px,10px 8px,11px 8px,12px 8px,14px 8px,3px 9px,5px 9px,6px 9px,7px 9px,9px 9px,10px 9px,11px 9px,12px 9px,14px 9px,3px 10px,5px 10px,6px 10px,7px 10px,9px 10px,10px 10px,11px 10px,12px 10px,14px 10px,3px 11px,14px 11px,3px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,14px 12px,3px 13px,14px 13px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px !important;
}

#outer #header .menu a[href$="/faq"]:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,3px 3px,14px 3px,3px 4px,14px 4px,3px 5px,14px 5px,3px 6px,14px 6px,3px 7px,14px 7px,3px 8px,14px 8px,3px 9px,4px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,4px 10px,7px 10px,5px 11px,7px 11px,5px 12px,6px 12px !important;
}

#outer #header .menu a[href$="/donate"]:before {
  box-shadow: 5px 2px,6px 2px,11px 2px,12px 2px,4px 3px,7px 3px,10px 3px,13px 3px,4px 4px,8px 4px,9px 4px,13px 4px,5px 5px,6px 5px,8px 5px,9px 5px,11px 5px,12px 5px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,2px 7px,8px 7px,9px 7px,15px 7px,2px 8px,8px 8px,9px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,8px 10px,9px 10px,15px 10px,2px 11px,8px 11px,9px 11px,15px 11px,2px 12px,8px 12px,9px 12px,15px 12px,2px 13px,8px 13px,9px 13px,15px 13px,2px 14px,8px 14px,9px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #main ul.navigation.actions>li>a[href$="/works/new"],
#outer #main ul.navigation.actions>li>a[href*="import"],
#outer #main ul.navigation.actions>li>a[href*="/tag_sets"],
#outer #main ul.navigation.actions>li>a[href*="/participants"],
#outer #main ul.navigation.actions>li>a[href*="/blocked/users"],
#outer #main ul.navigation.actions>li>a[href*="/muted/users"] {
  position: relative !important;
  padding-left: 30px !important;
}

#outer #main ul.navigation.actions>li>form.ajax-create-destroy {
  position: relative !important;
  display: inline-block !important;
  margin: 0 !important;
}

#outer #main ul.navigation.actions>li>form.ajax-create-destroy input[type="submit"] {
  padding-left: 30px !important;
}

#outer #main #user-works>h3.heading,
#outer #main #user-series>h3.heading,
#outer #main #user-bookmarks>h3.heading {
  position: relative !important;
  padding-left: 28px !important;
}

#outer #main ul.navigation.actions>li>a:hover:before,
#outer #main ul.navigation.actions>li>a:focus:before,
#outer #main ul.navigation.actions>li>form.ajax-create-destroy:hover:before,
#outer #main ul.actions li[id^="block_link_"]>a:hover:before {
  color: #3a2a05 !important;
}

#outer #main li.medium>h3.heading a {
  position: relative !important;
  padding-left: 26px !important;
}

#outer #main li.medium>h3.heading a[href*="/media/Anime"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Books"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Cartoons"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Celebrities"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Movies"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Music"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Other"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Theater"]:before,
#outer #main li.medium>h3.heading a[href*="/media/TV"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Video"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Uncategorized"]:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 6px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
}

#outer #header .menu a[href*="/media/Anime"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Anime"]:before {
  box-shadow: 8px 2px,9px 2px,8px 3px,9px 3px,8px 4px,9px 4px,7px 5px,8px 5px,9px 5px,10px 5px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,1px 8px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,16px 8px,1px 9px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,16px 9px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,13px 10px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,7px 12px,8px 12px,9px 12px,10px 12px,8px 13px,9px 13px,8px 14px,9px 14px,8px 15px,9px 15px !important;
}

#outer #header .menu a[href*="/media/Books"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Books"]:before {
  box-shadow: 4px 3px,5px 3px,6px 3px,7px 3px,10px 3px,11px 3px,12px 3px,13px 3px,2px 4px,3px 4px,8px 4px,9px 4px,14px 4px,15px 4px,2px 5px,8px 5px,9px 5px,15px 5px,2px 6px,4px 6px,5px 6px,6px 6px,8px 6px,9px 6px,11px 6px,12px 6px,13px 6px,15px 6px,2px 7px,8px 7px,9px 7px,15px 7px,2px 8px,4px 8px,5px 8px,6px 8px,8px 8px,9px 8px,11px 8px,12px 8px,13px 8px,15px 8px,2px 9px,8px 9px,9px 9px,15px 9px,2px 10px,4px 10px,5px 10px,6px 10px,8px 10px,9px 10px,11px 10px,12px 10px,13px 10px,15px 10px,2px 11px,8px 11px,9px 11px,15px 11px,2px 12px,4px 12px,5px 12px,6px 12px,8px 12px,9px 12px,11px 12px,12px 12px,13px 12px,15px 12px,2px 13px,8px 13px,9px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #header .menu a[href*="/media/Cartoons"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Cartoons"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,7px 3px,15px 3px,2px 4px,7px 4px,15px 4px,2px 5px,7px 5px,15px 5px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,2px 7px,15px 7px,2px 8px,15px 8px,2px 9px,15px 9px,2px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,2px 11px,9px 11px,15px 11px,2px 12px,9px 12px,15px 12px,2px 13px,9px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #header .menu a[href*="/media/Celebrities"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Celebrities"]:before {
  box-shadow: 8px 2px,9px 2px,7px 3px,8px 3px,9px 3px,10px 3px,7px 4px,8px 4px,9px 4px,10px 4px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,3px 13px,4px 13px,5px 13px,6px 13px,11px 13px,12px 13px,13px 13px,14px 13px,3px 14px,4px 14px,5px 14px,12px 14px,13px 14px,14px 14px,2px 15px,3px 15px,14px 15px,15px 15px !important;
}

#outer #header .menu a[href*="/media/Movies"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Movies"]:before {
  box-shadow: 1px 4px,2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,1px 5px,2px 5px,5px 5px,6px 5px,9px 5px,10px 5px,13px 5px,14px 5px,15px 5px,16px 5px,1px 6px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,1px 7px,16px 7px,1px 8px,16px 8px,1px 9px,16px 9px,1px 10px,16px 10px,1px 11px,2px 11px,3px 11px,4px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px,15px 11px,16px 11px,1px 12px,2px 12px,5px 12px,6px 12px,9px 12px,10px 12px,13px 12px,14px 12px,15px 12px,16px 12px,1px 13px,2px 13px,3px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,10px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,16px 13px !important;
}

#outer #header .menu a[href*="/media/Music"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Music"]:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,4px 4px,5px 4px,13px 4px,14px 4px,4px 5px,5px 5px,13px 5px,14px 5px,4px 6px,5px 6px,13px 6px,14px 6px,4px 7px,5px 7px,13px 7px,14px 7px,4px 8px,5px 8px,13px 8px,14px 8px,4px 9px,5px 9px,13px 9px,14px 9px,4px 10px,5px 10px,13px 10px,14px 10px,2px 11px,3px 11px,4px 11px,5px 11px,12px 11px,13px 11px,14px 11px,15px 11px,1px 12px,2px 12px,3px 12px,4px 12px,5px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,1px 13px,2px 13px,3px 13px,4px 13px,5px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #header .menu a[href*="/media/Other"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Other"]:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,4px 5px,5px 5px,6px 5px,7px 5px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,7px 12px,8px 12px,6px 13px,7px 13px,8px 13px,9px 13px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px !important;
}

#outer #header .menu a[href*="/media/Theater"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Theater"]:before {
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,1px 2px,2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,2px 3px,3px 3px,5px 3px,6px 3px,11px 3px,12px 3px,14px 3px,15px 3px,2px 4px,3px 4px,5px 4px,6px 4px,11px 4px,12px 4px,14px 4px,15px 4px,2px 5px,3px 5px,5px 5px,6px 5px,11px 5px,12px 5px,14px 5px,15px 5px,2px 6px,3px 6px,5px 6px,6px 6px,11px 6px,12px 6px,14px 6px,15px 6px,2px 7px,3px 7px,5px 7px,6px 7px,11px 7px,12px 7px,14px 7px,15px 7px,2px 8px,3px 8px,5px 8px,6px 8px,11px 8px,12px 8px,14px 8px,15px 8px,2px 9px,3px 9px,5px 9px,6px 9px,11px 9px,12px 9px,14px 9px,15px 9px,2px 10px,3px 10px,5px 10px,6px 10px,11px 10px,12px 10px,14px 10px,15px 10px,2px 11px,3px 11px,5px 11px,6px 11px,11px 11px,12px 11px,14px 11px,15px 11px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,1px 14px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px,1px 15px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px,16px 15px !important;
}

#outer #header .menu a[href*="/media/TV"]:before,
#outer #main li.medium>h3.heading a[href*="/media/TV"]:before {
  box-shadow: 4px 1px,5px 1px,13px 1px,14px 1px,5px 2px,6px 2px,12px 2px,13px 2px,6px 3px,7px 3px,11px 3px,12px 3px,7px 4px,8px 4px,10px 4px,11px 4px,8px 5px,9px 5px,10px 5px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,2px 7px,15px 7px,2px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,15px 8px,2px 9px,4px 9px,11px 9px,13px 9px,15px 9px,2px 10px,4px 10px,11px 10px,13px 10px,15px 10px,2px 11px,4px 11px,11px 11px,15px 11px,2px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,13px 12px,15px 12px,2px 13px,13px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,4px 15px,5px 15px,12px 15px,13px 15px !important;
}

#outer #header .menu a[href*="/media/Video"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Video"]:before {
  box-shadow: 3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,2px 4px,3px 4px,14px 4px,15px 4px,2px 5px,15px 5px,2px 6px,5px 6px,12px 6px,13px 6px,15px 6px,2px 7px,4px 7px,5px 7px,6px 7px,15px 7px,2px 8px,5px 8px,10px 8px,11px 8px,15px 8px,2px 9px,15px 9px,2px 10px,3px 10px,14px 10px,15px 10px,3px 11px,4px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px !important;
}

#outer #header .menu a[href*="/media/Uncategorized"]:before,
#outer #main li.medium>h3.heading a[href*="/media/Uncategorized"]:before {
  box-shadow: 6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,3px 4px,4px 4px,5px 4px,6px 4px,11px 4px,12px 4px,13px 4px,14px 4px,3px 5px,4px 5px,5px 5px,12px 5px,13px 5px,14px 5px,3px 6px,4px 6px,12px 6px,13px 6px,14px 6px,12px 7px,13px 7px,14px 7px,10px 8px,11px 8px,12px 8px,13px 8px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,6px 10px,7px 10px,8px 10px,9px 10px,6px 11px,7px 11px,8px 11px,6px 12px,7px 12px,8px 12px,6px 14px,7px 14px,8px 14px,6px 15px,7px 15px,8px 15px !important;
}

#outer #main>.flash.notice {
  position: relative !important;
  padding-left: 68px !important;
  min-height: 34px !important;
}

#outer #main>.flash.notice:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 12px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,2px 2px,24px 2px,1px 3px,25px 3px,1px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,25px 4px,1px 5px,4px 5px,22px 5px,25px 5px,1px 6px,4px 6px,22px 6px,25px 6px,1px 7px,4px 7px,22px 7px,25px 7px,1px 8px,4px 8px,9px 8px,13px 8px,16px 8px,22px 8px,25px 8px,1px 9px,4px 9px,9px 9px,13px 9px,16px 9px,22px 9px,25px 9px,1px 10px,4px 10px,13px 10px,22px 10px,25px 10px,1px 11px,4px 11px,13px 11px,22px 11px,25px 11px,1px 12px,4px 12px,12px 12px,13px 12px,22px 12px,25px 12px,1px 13px,4px 13px,22px 13px,25px 13px,1px 14px,4px 14px,10px 14px,15px 14px,22px 14px,25px 14px,1px 15px,4px 15px,11px 15px,12px 15px,13px 15px,14px 15px,22px 15px,25px 15px,1px 16px,4px 16px,22px 16px,25px 16px,1px 17px,4px 17px,22px 17px,25px 17px,1px 18px,5px 18px,6px 18px,7px 18px,8px 18px,9px 18px,10px 18px,11px 18px,12px 18px,13px 18px,14px 18px,15px 18px,16px 18px,17px 18px,18px 18px,19px 18px,20px 18px,21px 18px,25px 18px,1px 19px,25px 19px,1px 20px,25px 20px,1px 21px,25px 21px,1px 22px,25px 22px,1px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,21px 23px,25px 23px,1px 24px,4px 24px,5px 24px,25px 24px,1px 25px,25px 25px,1px 26px,25px 26px,1px 27px,25px 27px,2px 28px,3px 28px,4px 28px,5px 28px,6px 28px,7px 28px,8px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,2px 29px,24px 29px,2px 30px,24px 30px,2px 31px,24px 31px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px !important;
}

#outer #main>.flash.caution {
  position: relative !important;
  padding-left: 68px !important;
  min-height: 34px !important;
}

#outer #main>.flash.caution:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 12px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,24px 1px,25px 1px,26px 1px,27px 1px,28px 1px,29px 1px,30px 1px,31px 1px,32px 1px,1px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,19px 2px,20px 2px,21px 2px,22px 2px,23px 2px,24px 2px,25px 2px,26px 2px,27px 2px,28px 2px,29px 2px,30px 2px,31px 2px,32px 2px,1px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,21px 3px,22px 3px,23px 3px,24px 3px,25px 3px,26px 3px,27px 3px,28px 3px,29px 3px,30px 3px,31px 3px,32px 3px,1px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,22px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,28px 4px,29px 4px,30px 4px,31px 4px,32px 4px,1px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,19px 5px,20px 5px,21px 5px,22px 5px,23px 5px,24px 5px,25px 5px,26px 5px,27px 5px,28px 5px,29px 5px,30px 5px,31px 5px,32px 5px,1px 6px,6px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,17px 6px,18px 6px,26px 6px,27px 6px,28px 6px,29px 6px,30px 6px,31px 6px,32px 6px,1px 7px,6px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,28px 7px,29px 7px,30px 7px,31px 7px,32px 7px,1px 8px,6px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,29px 8px,30px 8px,31px 8px,32px 8px,1px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,29px 9px,30px 9px,31px 9px,32px 9px,1px 10px,11px 10px,12px 10px,13px 10px,14px 10px,21px 10px,22px 10px,23px 10px,30px 10px,31px 10px,32px 10px,1px 11px,11px 11px,12px 11px,13px 11px,14px 11px,21px 11px,22px 11px,23px 11px,30px 11px,31px 11px,32px 11px,1px 12px,11px 12px,12px 12px,13px 12px,14px 12px,21px 12px,22px 12px,23px 12px,30px 12px,31px 12px,32px 12px,1px 13px,11px 13px,12px 13px,13px 13px,14px 13px,21px 13px,22px 13px,23px 13px,30px 13px,31px 13px,32px 13px,1px 14px,11px 14px,12px 14px,13px 14px,14px 14px,21px 14px,22px 14px,23px 14px,30px 14px,31px 14px,32px 14px,1px 15px,11px 15px,12px 15px,13px 15px,14px 15px,21px 15px,22px 15px,23px 15px,30px 15px,31px 15px,32px 15px,1px 16px,11px 16px,12px 16px,13px 16px,14px 16px,21px 16px,22px 16px,23px 16px,30px 16px,31px 16px,32px 16px,1px 17px,11px 17px,12px 17px,13px 17px,14px 17px,21px 17px,22px 17px,23px 17px,30px 17px,31px 17px,32px 17px,1px 18px,11px 18px,12px 18px,13px 18px,14px 18px,21px 18px,22px 18px,23px 18px,30px 18px,31px 18px,32px 18px,1px 19px,11px 19px,12px 19px,13px 19px,14px 19px,21px 19px,22px 19px,23px 19px,30px 19px,31px 19px,32px 19px,1px 20px,11px 20px,12px 20px,13px 20px,14px 20px,21px 20px,22px 20px,23px 20px,30px 20px,31px 20px,32px 20px,1px 21px,7px 21px,8px 21px,9px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,30px 21px,31px 21px,32px 21px,1px 22px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,21px 22px,22px 22px,23px 22px,30px 22px,31px 22px,32px 22px,1px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,21px 23px,22px 23px,23px 23px,30px 23px,31px 23px,32px 23px,1px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,21px 24px,22px 24px,23px 24px,29px 24px,30px 24px,31px 24px,32px 24px,1px 25px,9px 25px,10px 25px,11px 25px,12px 25px,13px 25px,14px 25px,29px 25px,30px 25px,31px 25px,32px 25px,1px 26px,9px 26px,10px 26px,11px 26px,12px 26px,13px 26px,28px 26px,29px 26px,30px 26px,31px 26px,32px 26px,1px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,26px 27px,27px 27px,28px 27px,29px 27px,30px 27px,31px 27px,32px 27px,1px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,25px 28px,26px 28px,27px 28px,28px 28px,29px 28px,30px 28px,31px 28px,32px 28px,1px 29px,9px 29px,10px 29px,11px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,23px 29px,24px 29px,25px 29px,26px 29px,27px 29px,28px 29px,29px 29px,30px 29px,31px 29px,32px 29px,1px 30px,9px 30px,10px 30px,11px 30px,12px 30px,13px 30px,14px 30px,15px 30px,16px 30px,17px 30px,18px 30px,19px 30px,20px 30px,21px 30px,22px 30px,23px 30px,24px 30px,25px 30px,26px 30px,27px 30px,28px 30px,29px 30px,30px 30px,31px 30px,32px 30px,1px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px,25px 31px,26px 31px,27px 31px,28px 31px,29px 31px,30px 31px,31px 31px,32px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px,26px 32px,27px 32px,28px 32px,29px 32px,30px 32px,31px 32px,32px 32px !important;
}

#outer #main>.flash.error {
  position: relative !important;
  padding-left: 68px !important;
  min-height: 34px !important;
}

#outer #main>.flash.error:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 12px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,24px 1px,25px 1px,26px 1px,27px 1px,28px 1px,29px 1px,30px 1px,31px 1px,32px 1px,1px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,19px 2px,20px 2px,21px 2px,22px 2px,23px 2px,24px 2px,25px 2px,26px 2px,27px 2px,28px 2px,29px 2px,30px 2px,31px 2px,32px 2px,1px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,21px 3px,22px 3px,23px 3px,24px 3px,25px 3px,26px 3px,27px 3px,28px 3px,29px 3px,30px 3px,31px 3px,32px 3px,1px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,22px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,28px 4px,29px 4px,30px 4px,31px 4px,32px 4px,1px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,19px 5px,20px 5px,21px 5px,22px 5px,23px 5px,24px 5px,25px 5px,26px 5px,27px 5px,28px 5px,29px 5px,30px 5px,31px 5px,32px 5px,1px 6px,6px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,17px 6px,18px 6px,26px 6px,27px 6px,28px 6px,29px 6px,30px 6px,31px 6px,32px 6px,1px 7px,6px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,28px 7px,29px 7px,30px 7px,31px 7px,32px 7px,1px 8px,6px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,29px 8px,30px 8px,31px 8px,32px 8px,1px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,29px 9px,30px 9px,31px 9px,32px 9px,1px 10px,11px 10px,12px 10px,13px 10px,14px 10px,21px 10px,22px 10px,23px 10px,30px 10px,31px 10px,32px 10px,1px 11px,11px 11px,12px 11px,13px 11px,14px 11px,21px 11px,22px 11px,23px 11px,30px 11px,31px 11px,32px 11px,1px 12px,11px 12px,12px 12px,13px 12px,14px 12px,21px 12px,22px 12px,23px 12px,30px 12px,31px 12px,32px 12px,1px 13px,11px 13px,12px 13px,13px 13px,14px 13px,21px 13px,22px 13px,23px 13px,30px 13px,31px 13px,32px 13px,1px 14px,11px 14px,12px 14px,13px 14px,14px 14px,21px 14px,22px 14px,23px 14px,30px 14px,31px 14px,32px 14px,1px 15px,11px 15px,12px 15px,13px 15px,14px 15px,21px 15px,22px 15px,23px 15px,30px 15px,31px 15px,32px 15px,1px 16px,11px 16px,12px 16px,13px 16px,14px 16px,21px 16px,22px 16px,23px 16px,30px 16px,31px 16px,32px 16px,1px 17px,11px 17px,12px 17px,13px 17px,14px 17px,21px 17px,22px 17px,23px 17px,30px 17px,31px 17px,32px 17px,1px 18px,11px 18px,12px 18px,13px 18px,14px 18px,21px 18px,22px 18px,23px 18px,30px 18px,31px 18px,32px 18px,1px 19px,11px 19px,12px 19px,13px 19px,14px 19px,21px 19px,22px 19px,23px 19px,30px 19px,31px 19px,32px 19px,1px 20px,11px 20px,12px 20px,13px 20px,14px 20px,21px 20px,22px 20px,23px 20px,30px 20px,31px 20px,32px 20px,1px 21px,7px 21px,8px 21px,9px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,30px 21px,31px 21px,32px 21px,1px 22px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,21px 22px,22px 22px,23px 22px,30px 22px,31px 22px,32px 22px,1px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,21px 23px,22px 23px,23px 23px,30px 23px,31px 23px,32px 23px,1px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,21px 24px,22px 24px,23px 24px,29px 24px,30px 24px,31px 24px,32px 24px,1px 25px,9px 25px,10px 25px,11px 25px,12px 25px,13px 25px,14px 25px,29px 25px,30px 25px,31px 25px,32px 25px,1px 26px,9px 26px,10px 26px,11px 26px,12px 26px,13px 26px,28px 26px,29px 26px,30px 26px,31px 26px,32px 26px,1px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,26px 27px,27px 27px,28px 27px,29px 27px,30px 27px,31px 27px,32px 27px,1px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,25px 28px,26px 28px,27px 28px,28px 28px,29px 28px,30px 28px,31px 28px,32px 28px,1px 29px,9px 29px,10px 29px,11px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,23px 29px,24px 29px,25px 29px,26px 29px,27px 29px,28px 29px,29px 29px,30px 29px,31px 29px,32px 29px,1px 30px,9px 30px,10px 30px,11px 30px,12px 30px,13px 30px,14px 30px,15px 30px,16px 30px,17px 30px,18px 30px,19px 30px,20px 30px,21px 30px,22px 30px,23px 30px,24px 30px,25px 30px,26px 30px,27px 30px,28px 30px,29px 30px,30px 30px,31px 30px,32px 30px,1px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px,25px 31px,26px 31px,27px 31px,28px 31px,29px 31px,30px 31px,31px 31px,32px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px,26px 32px,27px 32px,28px 32px,29px 32px,30px 32px,31px 32px,32px 32px !important;
}

#outer #main>.flash.alert {
  position: relative !important;
  padding-left: 68px !important;
  min-height: 34px !important;
}

#outer #main>.flash.alert:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 12px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,24px 1px,25px 1px,26px 1px,27px 1px,28px 1px,29px 1px,30px 1px,31px 1px,32px 1px,1px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,19px 2px,20px 2px,21px 2px,22px 2px,23px 2px,24px 2px,25px 2px,26px 2px,27px 2px,28px 2px,29px 2px,30px 2px,31px 2px,32px 2px,1px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,21px 3px,22px 3px,23px 3px,24px 3px,25px 3px,26px 3px,27px 3px,28px 3px,29px 3px,30px 3px,31px 3px,32px 3px,1px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,22px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,28px 4px,29px 4px,30px 4px,31px 4px,32px 4px,1px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,19px 5px,20px 5px,21px 5px,22px 5px,23px 5px,24px 5px,25px 5px,26px 5px,27px 5px,28px 5px,29px 5px,30px 5px,31px 5px,32px 5px,1px 6px,6px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,17px 6px,18px 6px,26px 6px,27px 6px,28px 6px,29px 6px,30px 6px,31px 6px,32px 6px,1px 7px,6px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,28px 7px,29px 7px,30px 7px,31px 7px,32px 7px,1px 8px,6px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,29px 8px,30px 8px,31px 8px,32px 8px,1px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,29px 9px,30px 9px,31px 9px,32px 9px,1px 10px,11px 10px,12px 10px,13px 10px,14px 10px,21px 10px,22px 10px,23px 10px,30px 10px,31px 10px,32px 10px,1px 11px,11px 11px,12px 11px,13px 11px,14px 11px,21px 11px,22px 11px,23px 11px,30px 11px,31px 11px,32px 11px,1px 12px,11px 12px,12px 12px,13px 12px,14px 12px,21px 12px,22px 12px,23px 12px,30px 12px,31px 12px,32px 12px,1px 13px,11px 13px,12px 13px,13px 13px,14px 13px,21px 13px,22px 13px,23px 13px,30px 13px,31px 13px,32px 13px,1px 14px,11px 14px,12px 14px,13px 14px,14px 14px,21px 14px,22px 14px,23px 14px,30px 14px,31px 14px,32px 14px,1px 15px,11px 15px,12px 15px,13px 15px,14px 15px,21px 15px,22px 15px,23px 15px,30px 15px,31px 15px,32px 15px,1px 16px,11px 16px,12px 16px,13px 16px,14px 16px,21px 16px,22px 16px,23px 16px,30px 16px,31px 16px,32px 16px,1px 17px,11px 17px,12px 17px,13px 17px,14px 17px,21px 17px,22px 17px,23px 17px,30px 17px,31px 17px,32px 17px,1px 18px,11px 18px,12px 18px,13px 18px,14px 18px,21px 18px,22px 18px,23px 18px,30px 18px,31px 18px,32px 18px,1px 19px,11px 19px,12px 19px,13px 19px,14px 19px,21px 19px,22px 19px,23px 19px,30px 19px,31px 19px,32px 19px,1px 20px,11px 20px,12px 20px,13px 20px,14px 20px,21px 20px,22px 20px,23px 20px,30px 20px,31px 20px,32px 20px,1px 21px,7px 21px,8px 21px,9px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,30px 21px,31px 21px,32px 21px,1px 22px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,21px 22px,22px 22px,23px 22px,30px 22px,31px 22px,32px 22px,1px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,21px 23px,22px 23px,23px 23px,30px 23px,31px 23px,32px 23px,1px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,21px 24px,22px 24px,23px 24px,29px 24px,30px 24px,31px 24px,32px 24px,1px 25px,9px 25px,10px 25px,11px 25px,12px 25px,13px 25px,14px 25px,29px 25px,30px 25px,31px 25px,32px 25px,1px 26px,9px 26px,10px 26px,11px 26px,12px 26px,13px 26px,28px 26px,29px 26px,30px 26px,31px 26px,32px 26px,1px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,26px 27px,27px 27px,28px 27px,29px 27px,30px 27px,31px 27px,32px 27px,1px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,25px 28px,26px 28px,27px 28px,28px 28px,29px 28px,30px 28px,31px 28px,32px 28px,1px 29px,9px 29px,10px 29px,11px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,23px 29px,24px 29px,25px 29px,26px 29px,27px 29px,28px 29px,29px 29px,30px 29px,31px 29px,32px 29px,1px 30px,9px 30px,10px 30px,11px 30px,12px 30px,13px 30px,14px 30px,15px 30px,16px 30px,17px 30px,18px 30px,19px 30px,20px 30px,21px 30px,22px 30px,23px 30px,24px 30px,25px 30px,26px 30px,27px 30px,28px 30px,29px 30px,30px 30px,31px 30px,32px 30px,1px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px,25px 31px,26px 31px,27px 31px,28px 31px,29px 31px,30px 31px,31px 31px,32px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px,26px 32px,27px 32px,28px 32px,29px 32px,30px 32px,31px 32px,32px 32px !important;
}

#outer #main dl.meta {
  position: relative !important;
  padding-left: 72px !important;
  min-height: 56px !important;
}

#outer #main dl.meta:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 22px !important;
  top: 20px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,1px 2px,19px 2px,20px 2px,1px 3px,19px 3px,21px 3px,1px 4px,19px 4px,22px 4px,1px 5px,19px 5px,23px 5px,1px 6px,7px 6px,8px 6px,9px 6px,11px 6px,12px 6px,13px 6px,14px 6px,16px 6px,17px 6px,18px 6px,19px 6px,24px 6px,1px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,1px 8px,5px 8px,6px 8px,7px 8px,9px 8px,10px 8px,11px 8px,13px 8px,14px 8px,15px 8px,16px 8px,17px 8px,25px 8px,1px 9px,25px 9px,1px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,16px 10px,18px 10px,19px 10px,20px 10px,21px 10px,25px 10px,1px 11px,25px 11px,1px 12px,5px 12px,6px 12px,7px 12px,9px 12px,10px 12px,11px 12px,13px 12px,14px 12px,15px 12px,17px 12px,18px 12px,19px 12px,20px 12px,25px 12px,1px 13px,25px 13px,1px 14px,25px 14px,1px 15px,7px 15px,8px 15px,9px 15px,10px 15px,12px 15px,13px 15px,14px 15px,15px 15px,17px 15px,18px 15px,19px 15px,20px 15px,21px 15px,25px 15px,1px 16px,25px 16px,1px 17px,5px 17px,6px 17px,7px 17px,8px 17px,10px 17px,11px 17px,12px 17px,13px 17px,15px 17px,16px 17px,17px 17px,18px 17px,20px 17px,21px 17px,25px 17px,1px 18px,25px 18px,1px 19px,5px 19px,6px 19px,8px 19px,9px 19px,10px 19px,11px 19px,13px 19px,14px 19px,15px 19px,16px 19px,18px 19px,19px 19px,20px 19px,21px 19px,25px 19px,1px 20px,25px 20px,1px 21px,5px 21px,6px 21px,7px 21px,8px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,16px 21px,17px 21px,18px 21px,19px 21px,25px 21px,1px 22px,25px 22px,1px 23px,25px 23px,1px 24px,7px 24px,8px 24px,9px 24px,10px 24px,12px 24px,13px 24px,14px 24px,16px 24px,17px 24px,19px 24px,20px 24px,21px 24px,25px 24px,1px 25px,25px 25px,1px 26px,5px 26px,6px 26px,7px 26px,8px 26px,10px 26px,11px 26px,12px 26px,14px 26px,15px 26px,16px 26px,18px 26px,19px 26px,20px 26px,21px 26px,25px 26px,1px 27px,25px 27px,1px 28px,5px 28px,6px 28px,7px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,15px 28px,16px 28px,17px 28px,18px 28px,20px 28px,21px 28px,25px 28px,1px 29px,25px 29px,1px 30px,25px 30px,1px 31px,25px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px !important;
}

#outer #small_login {
  position: relative !important;
  padding-left: 62px !important;
  min-height: 56px !important;
}

#outer #small_login:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 16px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,2px 2px,24px 2px,1px 3px,25px 3px,1px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,25px 4px,1px 5px,4px 5px,22px 5px,25px 5px,1px 6px,4px 6px,22px 6px,25px 6px,1px 7px,4px 7px,22px 7px,25px 7px,1px 8px,4px 8px,9px 8px,13px 8px,16px 8px,22px 8px,25px 8px,1px 9px,4px 9px,9px 9px,13px 9px,16px 9px,22px 9px,25px 9px,1px 10px,4px 10px,13px 10px,22px 10px,25px 10px,1px 11px,4px 11px,13px 11px,22px 11px,25px 11px,1px 12px,4px 12px,12px 12px,13px 12px,22px 12px,25px 12px,1px 13px,4px 13px,22px 13px,25px 13px,1px 14px,4px 14px,10px 14px,15px 14px,22px 14px,25px 14px,1px 15px,4px 15px,11px 15px,12px 15px,13px 15px,14px 15px,22px 15px,25px 15px,1px 16px,4px 16px,22px 16px,25px 16px,1px 17px,4px 17px,22px 17px,25px 17px,1px 18px,5px 18px,6px 18px,7px 18px,8px 18px,9px 18px,10px 18px,11px 18px,12px 18px,13px 18px,14px 18px,15px 18px,16px 18px,17px 18px,18px 18px,19px 18px,20px 18px,21px 18px,25px 18px,1px 19px,25px 19px,1px 20px,25px 20px,1px 21px,25px 21px,1px 22px,25px 22px,1px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,21px 23px,25px 23px,1px 24px,4px 24px,5px 24px,25px 24px,1px 25px,25px 25px,1px 26px,25px 26px,1px 27px,25px 27px,2px 28px,3px 28px,4px 28px,5px 28px,6px 28px,7px 28px,8px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,2px 29px,24px 29px,2px 30px,24px 30px,2px 31px,24px 31px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px !important;
}

#outer #main #work-filters {
  position: relative !important;
  padding-left: 66px !important;
  min-height: 56px !important;
}

#outer #main #work-filters:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 16px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,14px 2px,21px 2px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,22px 3px,23px 3px,24px 3px,25px 3px,26px 3px,27px 3px,28px 3px,29px 3px,30px 3px,31px 3px,4px 4px,13px 4px,15px 4px,20px 4px,22px 4px,31px 4px,32px 4px,3px 5px,13px 5px,14px 5px,15px 5px,20px 5px,21px 5px,22px 5px,30px 5px,32px 5px,2px 6px,29px 6px,32px 6px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,17px 7px,18px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,26px 7px,27px 7px,28px 7px,32px 7px,1px 8px,28px 8px,32px 8px,1px 9px,28px 9px,32px 9px,1px 10px,18px 10px,28px 10px,32px 10px,1px 11px,17px 11px,18px 11px,28px 11px,32px 11px,1px 12px,15px 12px,16px 12px,17px 12px,18px 12px,28px 12px,32px 12px,1px 13px,14px 13px,15px 13px,17px 13px,18px 13px,28px 13px,32px 13px,1px 14px,13px 14px,14px 14px,17px 14px,18px 14px,28px 14px,32px 14px,1px 15px,12px 15px,13px 15px,17px 15px,18px 15px,28px 15px,32px 15px,1px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px,17px 16px,18px 16px,28px 16px,32px 16px,1px 17px,10px 17px,11px 17px,17px 17px,18px 17px,28px 17px,32px 17px,1px 18px,9px 18px,17px 18px,18px 18px,28px 18px,32px 18px,1px 19px,8px 19px,17px 19px,18px 19px,28px 19px,32px 19px,1px 20px,7px 20px,17px 20px,18px 20px,28px 20px,32px 20px,1px 21px,5px 21px,6px 21px,7px 21px,8px 21px,9px 21px,15px 21px,16px 21px,17px 21px,18px 21px,19px 21px,20px 21px,28px 21px,31px 21px,1px 22px,28px 22px,30px 22px,1px 23px,28px 23px,29px 23px,2px 24px,3px 24px,4px 24px,5px 24px,6px 24px,7px 24px,8px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,15px 24px,16px 24px,17px 24px,18px 24px,19px 24px,20px 24px,21px 24px,22px 24px,23px 24px,24px 24px,25px 24px,26px 24px,27px 24px,28px 24px !important;
}

#outer #main #bookmark-filters {
  position: relative !important;
  padding-left: 66px !important;
  min-height: 56px !important;
}

#outer #main #bookmark-filters:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 16px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,14px 2px,21px 2px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,22px 3px,23px 3px,24px 3px,25px 3px,26px 3px,27px 3px,28px 3px,29px 3px,30px 3px,31px 3px,4px 4px,13px 4px,15px 4px,20px 4px,22px 4px,31px 4px,32px 4px,3px 5px,13px 5px,14px 5px,15px 5px,20px 5px,21px 5px,22px 5px,30px 5px,32px 5px,2px 6px,29px 6px,32px 6px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,17px 7px,18px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,26px 7px,27px 7px,28px 7px,32px 7px,1px 8px,28px 8px,32px 8px,1px 9px,28px 9px,32px 9px,1px 10px,18px 10px,28px 10px,32px 10px,1px 11px,17px 11px,18px 11px,28px 11px,32px 11px,1px 12px,15px 12px,16px 12px,17px 12px,18px 12px,28px 12px,32px 12px,1px 13px,14px 13px,15px 13px,17px 13px,18px 13px,28px 13px,32px 13px,1px 14px,13px 14px,14px 14px,17px 14px,18px 14px,28px 14px,32px 14px,1px 15px,12px 15px,13px 15px,17px 15px,18px 15px,28px 15px,32px 15px,1px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px,17px 16px,18px 16px,28px 16px,32px 16px,1px 17px,10px 17px,11px 17px,17px 17px,18px 17px,28px 17px,32px 17px,1px 18px,9px 18px,17px 18px,18px 18px,28px 18px,32px 18px,1px 19px,8px 19px,17px 19px,18px 19px,28px 19px,32px 19px,1px 20px,7px 20px,17px 20px,18px 20px,28px 20px,32px 20px,1px 21px,5px 21px,6px 21px,7px 21px,8px 21px,9px 21px,15px 21px,16px 21px,17px 21px,18px 21px,19px 21px,20px 21px,28px 21px,31px 21px,1px 22px,28px 22px,30px 22px,1px 23px,28px 23px,29px 23px,2px 24px,3px 24px,4px 24px,5px 24px,6px 24px,7px 24px,8px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,15px 24px,16px 24px,17px 24px,18px 24px,19px 24px,20px 24px,21px 24px,22px 24px,23px 24px,24px 24px,25px 24px,26px 24px,27px 24px,28px 24px !important;
}

#outer #main.works-index h2.heading:before,
#outer #main.works-show h2.heading:before,
#outer #main.chapters-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 43px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,1px 2px,19px 2px,20px 2px,1px 3px,19px 3px,21px 3px,1px 4px,19px 4px,22px 4px,1px 5px,19px 5px,23px 5px,1px 6px,7px 6px,8px 6px,9px 6px,11px 6px,12px 6px,13px 6px,14px 6px,16px 6px,17px 6px,18px 6px,19px 6px,24px 6px,1px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,1px 8px,5px 8px,6px 8px,7px 8px,9px 8px,10px 8px,11px 8px,13px 8px,14px 8px,15px 8px,16px 8px,17px 8px,25px 8px,1px 9px,25px 9px,1px 10px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,16px 10px,18px 10px,19px 10px,20px 10px,21px 10px,25px 10px,1px 11px,25px 11px,1px 12px,5px 12px,6px 12px,7px 12px,9px 12px,10px 12px,11px 12px,13px 12px,14px 12px,15px 12px,17px 12px,18px 12px,19px 12px,20px 12px,25px 12px,1px 13px,25px 13px,1px 14px,25px 14px,1px 15px,7px 15px,8px 15px,9px 15px,10px 15px,12px 15px,13px 15px,14px 15px,15px 15px,17px 15px,18px 15px,19px 15px,20px 15px,21px 15px,25px 15px,1px 16px,25px 16px,1px 17px,5px 17px,6px 17px,7px 17px,8px 17px,10px 17px,11px 17px,12px 17px,13px 17px,15px 17px,16px 17px,17px 17px,18px 17px,20px 17px,21px 17px,25px 17px,1px 18px,25px 18px,1px 19px,5px 19px,6px 19px,8px 19px,9px 19px,10px 19px,11px 19px,13px 19px,14px 19px,15px 19px,16px 19px,18px 19px,19px 19px,20px 19px,21px 19px,25px 19px,1px 20px,25px 20px,1px 21px,5px 21px,6px 21px,7px 21px,8px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,16px 21px,17px 21px,18px 21px,19px 21px,25px 21px,1px 22px,25px 22px,1px 23px,25px 23px,1px 24px,7px 24px,8px 24px,9px 24px,10px 24px,12px 24px,13px 24px,14px 24px,16px 24px,17px 24px,19px 24px,20px 24px,21px 24px,25px 24px,1px 25px,25px 25px,1px 26px,5px 26px,6px 26px,7px 26px,8px 26px,10px 26px,11px 26px,12px 26px,14px 26px,15px 26px,16px 26px,18px 26px,19px 26px,20px 26px,21px 26px,25px 26px,1px 27px,25px 27px,1px 28px,5px 28px,6px 28px,7px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,15px 28px,16px 28px,17px 28px,18px 28px,20px 28px,21px 28px,25px 28px,1px 29px,25px 29px,1px 30px,25px 30px,1px 31px,25px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px !important;
}

#outer #main.works-new h2.heading:before,
#outer #main.works-edit h2.heading:before,
#outer #main.works-drafts h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 42px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,1px 2px,18px 2px,19px 2px,1px 3px,4px 3px,5px 3px,6px 3px,8px 3px,18px 3px,20px 3px,1px 4px,4px 4px,5px 4px,6px 4px,8px 4px,18px 4px,21px 4px,1px 5px,4px 5px,5px 5px,6px 5px,8px 5px,18px 5px,22px 5px,1px 6px,4px 6px,5px 6px,6px 6px,8px 6px,18px 6px,23px 6px,1px 7px,4px 7px,5px 7px,6px 7px,8px 7px,18px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,1px 8px,4px 8px,5px 8px,6px 8px,8px 8px,24px 8px,1px 9px,4px 9px,5px 9px,6px 9px,8px 9px,24px 9px,1px 10px,4px 10px,5px 10px,6px 10px,8px 10px,24px 10px,1px 11px,4px 11px,5px 11px,6px 11px,8px 11px,24px 11px,1px 12px,4px 12px,5px 12px,6px 12px,8px 12px,24px 12px,1px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,24px 13px,1px 14px,4px 14px,8px 14px,24px 14px,1px 15px,4px 15px,8px 15px,24px 15px,1px 16px,4px 16px,8px 16px,24px 16px,1px 17px,4px 17px,8px 17px,24px 17px,1px 18px,4px 18px,8px 18px,24px 18px,1px 19px,5px 19px,6px 19px,7px 19px,24px 19px,1px 20px,4px 20px,5px 20px,6px 20px,7px 20px,8px 20px,24px 20px,1px 21px,4px 21px,5px 21px,6px 21px,7px 21px,8px 21px,24px 21px,1px 22px,4px 22px,5px 22px,6px 22px,7px 22px,8px 22px,9px 22px,24px 22px,1px 23px,4px 23px,5px 23px,6px 23px,7px 23px,8px 23px,9px 23px,24px 23px,1px 24px,4px 24px,5px 24px,6px 24px,7px 24px,9px 24px,15px 24px,16px 24px,17px 24px,18px 24px,19px 24px,20px 24px,21px 24px,22px 24px,24px 24px,1px 25px,4px 25px,5px 25px,6px 25px,7px 25px,8px 25px,9px 25px,16px 25px,17px 25px,18px 25px,19px 25px,20px 25px,21px 25px,22px 25px,24px 25px,1px 26px,5px 26px,6px 26px,8px 26px,14px 26px,15px 26px,16px 26px,17px 26px,18px 26px,19px 26px,20px 26px,21px 26px,22px 26px,24px 26px,1px 27px,5px 27px,6px 27px,7px 27px,8px 27px,13px 27px,14px 27px,15px 27px,16px 27px,17px 27px,18px 27px,19px 27px,20px 27px,21px 27px,22px 27px,24px 27px,1px 28px,6px 28px,7px 28px,8px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,24px 28px,1px 29px,8px 29px,9px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,24px 29px,1px 30px,24px 30px,1px 31px,24px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px !important;
}

#outer #main.series-index h2.heading:before,
#outer #main.series-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 38px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 10px 1px,9px 2px,11px 2px,8px 3px,12px 3px,7px 4px,13px 4px,6px 5px,14px 5px,5px 6px,10px 6px,15px 6px,4px 7px,10px 7px,11px 7px,16px 7px,3px 8px,10px 8px,12px 8px,17px 8px,2px 9px,10px 9px,13px 9px,18px 9px,1px 10px,10px 10px,12px 10px,14px 10px,19px 10px,2px 11px,10px 11px,11px 11px,15px 11px,20px 11px,3px 12px,10px 12px,19px 12px,2px 13px,4px 13px,10px 13px,18px 13px,1px 14px,5px 14px,10px 14px,17px 14px,19px 14px,2px 15px,6px 15px,10px 15px,16px 15px,20px 15px,3px 16px,7px 16px,15px 16px,19px 16px,2px 17px,4px 17px,8px 17px,14px 17px,18px 17px,1px 18px,5px 18px,9px 18px,13px 18px,17px 18px,19px 18px,2px 19px,6px 19px,10px 19px,12px 19px,16px 19px,20px 19px,3px 20px,7px 20px,11px 20px,15px 20px,19px 20px,2px 21px,4px 21px,8px 21px,14px 21px,18px 21px,1px 22px,5px 22px,9px 22px,13px 22px,17px 22px,19px 22px,2px 23px,6px 23px,10px 23px,12px 23px,16px 23px,20px 23px,3px 24px,7px 24px,11px 24px,15px 24px,19px 24px,4px 25px,8px 25px,14px 25px,18px 25px,5px 26px,9px 26px,13px 26px,17px 26px,6px 27px,10px 27px,12px 27px,16px 27px,7px 28px,11px 28px,15px 28px,8px 29px,14px 29px,9px 30px,13px 30px,10px 31px,12px 31px,11px 32px !important;
}

#outer #main.bookmarks-index h2.heading:before,
#outer #main.bookmarks-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 16px 1px,15px 2px,17px 2px,14px 3px,18px 3px,13px 4px,19px 4px,12px 5px,18px 5px,19px 5px,20px 5px,11px 6px,17px 6px,18px 6px,19px 6px,20px 6px,21px 6px,10px 7px,16px 7px,17px 7px,18px 7px,19px 7px,20px 7px,21px 7px,22px 7px,9px 8px,15px 8px,16px 8px,17px 8px,18px 8px,19px 8px,20px 8px,21px 8px,23px 8px,8px 9px,15px 9px,17px 9px,18px 9px,19px 9px,20px 9px,24px 9px,7px 10px,14px 10px,16px 10px,17px 10px,18px 10px,19px 10px,25px 10px,6px 11px,13px 11px,16px 11px,17px 11px,18px 11px,26px 11px,5px 12px,15px 12px,16px 12px,17px 12px,27px 12px,4px 13px,16px 13px,28px 13px,3px 14px,15px 14px,29px 14px,2px 15px,19px 15px,20px 15px,21px 15px,22px 15px,23px 15px,24px 15px,30px 15px,1px 16px,13px 16px,18px 16px,25px 16px,31px 16px,2px 17px,12px 17px,17px 17px,26px 17px,32px 17px,3px 18px,11px 18px,12px 18px,16px 18px,19px 18px,20px 18px,27px 18px,31px 18px,4px 19px,11px 19px,12px 19px,13px 19px,16px 19px,17px 19px,18px 19px,21px 19px,28px 19px,30px 19px,5px 20px,12px 20px,13px 20px,14px 20px,15px 20px,18px 20px,19px 20px,20px 20px,21px 20px,22px 20px,23px 20px,24px 20px,25px 20px,29px 20px,30px 20px,31px 20px,32px 20px,6px 21px,15px 21px,19px 21px,20px 21px,30px 21px,31px 21px,32px 21px,7px 22px,16px 22px,30px 22px,31px 22px,32px 22px,8px 23px,17px 23px,30px 23px,31px 23px,32px 23px,9px 24px,18px 24px,19px 24px,30px 24px,31px 24px,32px 24px,10px 25px,20px 25px,21px 25px,22px 25px,23px 25px,24px 25px,25px 25px,26px 25px,27px 25px,30px 25px,31px 25px,32px 25px,11px 26px,23px 26px,28px 26px,29px 26px,30px 26px,31px 26px,32px 26px,12px 27px,22px 27px,30px 27px,31px 27px,32px 27px,13px 28px,21px 28px,14px 29px,20px 29px,15px 30px,19px 30px,16px 31px,18px 31px,17px 32px !important;
}

#outer #main.collections-index h2.heading:before,
#outer #main.collections-show h2.heading:before,
#outer #main.inbox-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,21px 1px,22px 1px,23px 1px,24px 1px,25px 1px,26px 1px,27px 1px,28px 1px,29px 1px,30px 1px,31px 1px,10px 2px,11px 2px,20px 2px,32px 2px,9px 3px,19px 3px,30px 3px,32px 3px,8px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,22px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,29px 4px,32px 4px,8px 5px,18px 5px,29px 5px,32px 5px,8px 6px,18px 6px,29px 6px,32px 6px,8px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,17px 7px,18px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,26px 7px,29px 7px,32px 7px,8px 8px,11px 8px,18px 8px,26px 8px,29px 8px,32px 8px,8px 9px,11px 9px,18px 9px,26px 9px,29px 9px,32px 9px,8px 10px,11px 10px,18px 10px,20px 10px,26px 10px,29px 10px,32px 10px,8px 11px,11px 11px,16px 11px,17px 11px,18px 11px,20px 11px,26px 11px,29px 11px,32px 11px,8px 12px,11px 12px,15px 12px,18px 12px,19px 12px,26px 12px,29px 12px,31px 12px,9px 13px,10px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,16px 13px,17px 13px,18px 13px,19px 13px,20px 13px,21px 13px,22px 13px,23px 13px,24px 13px,25px 13px,26px 13px,27px 13px,28px 13px,29px 13px,30px 13px,32px 13px,8px 14px,11px 14px,17px 14px,18px 14px,19px 14px,22px 14px,26px 14px,29px 14px,32px 14px,8px 15px,11px 15px,15px 15px,16px 15px,18px 15px,20px 15px,21px 15px,26px 15px,29px 15px,32px 15px,8px 16px,11px 16px,18px 16px,26px 16px,29px 16px,32px 16px,1px 17px,2px 17px,3px 17px,4px 17px,5px 17px,6px 17px,7px 17px,8px 17px,9px 17px,10px 17px,11px 17px,12px 17px,13px 17px,14px 17px,15px 17px,16px 17px,17px 17px,18px 17px,19px 17px,20px 17px,21px 17px,22px 17px,23px 17px,24px 17px,26px 17px,29px 17px,32px 17px,1px 18px,24px 18px,26px 18px,29px 18px,32px 18px,1px 19px,19px 19px,20px 19px,21px 19px,24px 19px,26px 19px,29px 19px,32px 19px,1px 20px,19px 20px,20px 20px,21px 20px,24px 20px,26px 20px,29px 20px,32px 20px,1px 21px,19px 21px,20px 21px,21px 21px,24px 21px,26px 21px,29px 21px,32px 21px,1px 22px,19px 22px,20px 22px,21px 22px,24px 22px,26px 22px,29px 22px,32px 22px,1px 23px,24px 23px,26px 23px,29px 23px,32px 23px,1px 24px,6px 24px,7px 24px,8px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,15px 24px,24px 24px,26px 24px,29px 24px,32px 24px,1px 25px,24px 25px,26px 25px,29px 25px,32px 25px,1px 26px,6px 26px,7px 26px,8px 26px,9px 26px,10px 26px,11px 26px,12px 26px,13px 26px,14px 26px,15px 26px,24px 26px,25px 26px,26px 26px,29px 26px,32px 26px,1px 27px,24px 27px,29px 27px,32px 27px,1px 28px,6px 28px,7px 28px,8px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,24px 28px,29px 28px,31px 28px,1px 29px,24px 29px,29px 29px,30px 29px,1px 30px,24px 30px,25px 30px,26px 30px,27px 30px,28px 30px,29px 30px,1px 31px,24px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px !important;
}

#outer #main.comments-show h2.heading:before,
#outer #main.comments-index h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 16px 1px,15px 2px,17px 2px,14px 3px,18px 3px,13px 4px,19px 4px,12px 5px,20px 5px,11px 6px,21px 6px,10px 7px,22px 7px,9px 8px,23px 8px,8px 9px,24px 9px,7px 10px,25px 10px,6px 11px,26px 11px,5px 12px,27px 12px,4px 13px,28px 13px,3px 14px,29px 14px,2px 15px,19px 15px,20px 15px,21px 15px,22px 15px,23px 15px,24px 15px,30px 15px,1px 16px,18px 16px,25px 16px,31px 16px,2px 17px,17px 17px,26px 17px,32px 17px,3px 18px,16px 18px,19px 18px,20px 18px,27px 18px,31px 18px,4px 19px,16px 19px,17px 19px,18px 19px,21px 19px,28px 19px,30px 19px,5px 20px,13px 20px,14px 20px,15px 20px,18px 20px,19px 20px,20px 20px,21px 20px,22px 20px,23px 20px,24px 20px,25px 20px,29px 20px,30px 20px,31px 20px,32px 20px,6px 21px,15px 21px,19px 21px,20px 21px,30px 21px,31px 21px,32px 21px,7px 22px,16px 22px,30px 22px,31px 22px,32px 22px,8px 23px,17px 23px,30px 23px,31px 23px,32px 23px,9px 24px,18px 24px,19px 24px,30px 24px,31px 24px,32px 24px,10px 25px,20px 25px,21px 25px,22px 25px,23px 25px,24px 25px,25px 25px,26px 25px,27px 25px,30px 25px,31px 25px,32px 25px,11px 26px,23px 26px,28px 26px,29px 26px,30px 26px,31px 26px,32px 26px,12px 27px,22px 27px,30px 27px,31px 27px,32px 27px,13px 28px,21px 28px,14px 29px,20px 29px,15px 30px,19px 30px,16px 31px,18px 31px,17px 32px !important;
}

#outer #main.users-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 43px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,2px 2px,24px 2px,1px 3px,25px 3px,1px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,25px 4px,1px 5px,4px 5px,22px 5px,25px 5px,1px 6px,4px 6px,22px 6px,25px 6px,1px 7px,4px 7px,22px 7px,25px 7px,1px 8px,4px 8px,9px 8px,13px 8px,16px 8px,22px 8px,25px 8px,1px 9px,4px 9px,9px 9px,13px 9px,16px 9px,22px 9px,25px 9px,1px 10px,4px 10px,13px 10px,22px 10px,25px 10px,1px 11px,4px 11px,13px 11px,22px 11px,25px 11px,1px 12px,4px 12px,12px 12px,13px 12px,22px 12px,25px 12px,1px 13px,4px 13px,22px 13px,25px 13px,1px 14px,4px 14px,10px 14px,15px 14px,22px 14px,25px 14px,1px 15px,4px 15px,11px 15px,12px 15px,13px 15px,14px 15px,22px 15px,25px 15px,1px 16px,4px 16px,22px 16px,25px 16px,1px 17px,4px 17px,22px 17px,25px 17px,1px 18px,5px 18px,6px 18px,7px 18px,8px 18px,9px 18px,10px 18px,11px 18px,12px 18px,13px 18px,14px 18px,15px 18px,16px 18px,17px 18px,18px 18px,19px 18px,20px 18px,21px 18px,25px 18px,1px 19px,25px 19px,1px 20px,25px 20px,1px 21px,25px 21px,1px 22px,25px 22px,1px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,21px 23px,25px 23px,1px 24px,4px 24px,5px 24px,25px 24px,1px 25px,25px 25px,1px 26px,25px 26px,1px 27px,25px 27px,2px 28px,3px 28px,4px 28px,5px 28px,6px 28px,7px 28px,8px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,2px 29px,24px 29px,2px 30px,24px 30px,2px 31px,24px 31px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px !important;
}

#outer #main.readings-index h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,19px 2px,20px 2px,21px 2px,22px 2px,23px 2px,24px 2px,25px 2px,26px 2px,27px 2px,28px 2px,5px 3px,7px 3px,9px 3px,11px 3px,13px 3px,15px 3px,17px 3px,19px 3px,21px 3px,23px 3px,25px 3px,28px 3px,5px 4px,8px 4px,10px 4px,12px 4px,14px 4px,16px 4px,18px 4px,20px 4px,22px 4px,24px 4px,26px 4px,28px 4px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,19px 5px,20px 5px,21px 5px,22px 5px,23px 5px,24px 5px,25px 5px,26px 5px,27px 5px,28px 5px,5px 6px,6px 6px,9px 6px,24px 6px,27px 6px,28px 6px,5px 7px,6px 7px,10px 7px,23px 7px,27px 7px,28px 7px,5px 8px,6px 8px,10px 8px,11px 8px,22px 8px,23px 8px,27px 8px,28px 8px,5px 9px,6px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,16px 9px,17px 9px,18px 9px,19px 9px,20px 9px,21px 9px,22px 9px,27px 9px,28px 9px,5px 10px,6px 10px,12px 10px,14px 10px,16px 10px,18px 10px,20px 10px,21px 10px,27px 10px,28px 10px,5px 11px,6px 11px,12px 11px,13px 11px,15px 11px,17px 11px,19px 11px,20px 11px,21px 11px,27px 11px,28px 11px,5px 12px,6px 12px,13px 12px,14px 12px,16px 12px,18px 12px,20px 12px,27px 12px,28px 12px,5px 13px,6px 13px,14px 13px,15px 13px,17px 13px,19px 13px,27px 13px,28px 13px,5px 14px,6px 14px,14px 14px,15px 14px,16px 14px,18px 14px,19px 14px,27px 14px,28px 14px,5px 15px,6px 15px,15px 15px,18px 15px,27px 15px,28px 15px,5px 16px,6px 16px,16px 16px,17px 16px,27px 16px,28px 16px,5px 17px,6px 17px,16px 17px,17px 17px,27px 17px,28px 17px,5px 18px,6px 18px,15px 18px,16px 18px,18px 18px,27px 18px,28px 18px,5px 19px,6px 19px,14px 19px,15px 19px,16px 19px,17px 19px,18px 19px,19px 19px,27px 19px,28px 19px,5px 20px,6px 20px,14px 20px,16px 20px,19px 20px,27px 20px,28px 20px,5px 21px,6px 21px,13px 21px,16px 21px,17px 21px,20px 21px,27px 21px,28px 21px,5px 22px,6px 22px,12px 22px,13px 22px,16px 22px,17px 22px,18px 22px,20px 22px,21px 22px,27px 22px,28px 22px,5px 23px,6px 23px,12px 23px,15px 23px,16px 23px,17px 23px,19px 23px,21px 23px,27px 23px,28px 23px,5px 24px,6px 24px,11px 24px,14px 24px,15px 24px,16px 24px,17px 24px,18px 24px,20px 24px,22px 24px,27px 24px,28px 24px,5px 25px,6px 25px,10px 25px,11px 25px,13px 25px,14px 25px,15px 25px,16px 25px,17px 25px,18px 25px,19px 25px,21px 25px,22px 25px,23px 25px,27px 25px,28px 25px,5px 26px,6px 26px,10px 26px,12px 26px,13px 26px,14px 26px,15px 26px,16px 26px,17px 26px,18px 26px,19px 26px,20px 26px,22px 26px,23px 26px,27px 26px,28px 26px,5px 27px,6px 27px,9px 27px,10px 27px,11px 27px,12px 27px,13px 27px,14px 27px,15px 27px,16px 27px,17px 27px,18px 27px,19px 27px,20px 27px,21px 27px,22px 27px,23px 27px,24px 27px,27px 27px,28px 27px,5px 28px,6px 28px,7px 28px,8px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,25px 28px,26px 28px,27px 28px,28px 28px,5px 29px,7px 29px,9px 29px,11px 29px,13px 29px,15px 29px,17px 29px,19px 29px,21px 29px,23px 29px,25px 29px,28px 29px,5px 30px,8px 30px,10px 30px,12px 30px,14px 30px,16px 30px,18px 30px,20px 30px,22px 30px,24px 30px,26px 30px,28px 30px,5px 31px,6px 31px,7px 31px,8px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px,25px 31px,26px 31px,27px 31px,28px 31px !important;
}

#outer #main.skins-index h2.heading:before,
#outer #main.skins-show h2.heading:before,
#outer #main.skins-new h2.heading:before,
#outer #main.skins-edit h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 43px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,1px 2px,19px 2px,20px 2px,1px 3px,19px 3px,21px 3px,1px 4px,19px 4px,22px 4px,1px 5px,4px 5px,10px 5px,16px 5px,19px 5px,23px 5px,1px 6px,19px 6px,24px 6px,1px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,1px 8px,10px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,16px 8px,25px 8px,1px 9px,10px 9px,16px 9px,25px 9px,1px 10px,10px 10px,16px 10px,25px 10px,1px 11px,4px 11px,10px 11px,13px 11px,14px 11px,15px 11px,16px 11px,17px 11px,18px 11px,19px 11px,22px 11px,25px 11px,1px 12px,10px 12px,13px 12px,19px 12px,25px 12px,1px 13px,10px 13px,13px 13px,19px 13px,25px 13px,1px 14px,10px 14px,11px 14px,12px 14px,13px 14px,19px 14px,25px 14px,1px 15px,13px 15px,19px 15px,25px 15px,1px 16px,13px 16px,19px 16px,25px 16px,1px 17px,4px 17px,10px 17px,13px 17px,14px 17px,15px 17px,16px 17px,17px 17px,18px 17px,19px 17px,22px 17px,25px 17px,1px 18px,25px 18px,1px 19px,25px 19px,1px 20px,25px 20px,1px 21px,25px 21px,1px 22px,25px 22px,1px 23px,4px 23px,9px 23px,10px 23px,11px 23px,16px 23px,22px 23px,25px 23px,1px 24px,8px 24px,12px 24px,25px 24px,1px 25px,7px 25px,13px 25px,25px 25px,1px 26px,7px 26px,13px 26px,25px 26px,1px 27px,7px 27px,13px 27px,25px 27px,1px 28px,8px 28px,12px 28px,25px 28px,1px 29px,4px 29px,9px 29px,10px 29px,11px 29px,16px 29px,22px 29px,25px 29px,1px 30px,25px 30px,1px 31px,25px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px !important;
}

#outer #main.preferences-show h2.heading:before,
#outer #main.preferences-edit h2.heading:before,
#outer #main.users-edit h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 20px 2px,21px 2px,22px 2px,23px 2px,24px 2px,25px 2px,26px 2px,20px 3px,26px 3px,20px 4px,22px 4px,24px 4px,26px 4px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,19px 5px,20px 5px,22px 5px,24px 5px,26px 5px,27px 5px,28px 5px,29px 5px,30px 5px,3px 6px,20px 6px,22px 6px,24px 6px,26px 6px,30px 6px,3px 7px,20px 7px,22px 7px,24px 7px,26px 7px,30px 7px,3px 8px,20px 8px,22px 8px,24px 8px,26px 8px,30px 8px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,16px 9px,17px 9px,18px 9px,19px 9px,20px 9px,22px 9px,24px 9px,26px 9px,27px 9px,28px 9px,29px 9px,30px 9px,20px 10px,22px 10px,24px 10px,26px 10px,6px 11px,11px 11px,16px 11px,20px 11px,26px 11px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,20px 12px,21px 12px,22px 12px,23px 12px,24px 12px,25px 12px,26px 12px,9px 13px,15px 13px,9px 14px,11px 14px,13px 14px,15px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,11px 15px,13px 15px,15px 15px,16px 15px,17px 15px,18px 15px,19px 15px,20px 15px,21px 15px,22px 15px,23px 15px,24px 15px,25px 15px,26px 15px,27px 15px,28px 15px,29px 15px,30px 15px,3px 16px,9px 16px,11px 16px,13px 16px,15px 16px,30px 16px,3px 17px,9px 17px,11px 17px,13px 17px,15px 17px,30px 17px,3px 18px,9px 18px,11px 18px,13px 18px,15px 18px,30px 18px,3px 19px,4px 19px,5px 19px,6px 19px,7px 19px,8px 19px,9px 19px,11px 19px,13px 19px,15px 19px,16px 19px,17px 19px,18px 19px,19px 19px,20px 19px,21px 19px,22px 19px,23px 19px,24px 19px,25px 19px,26px 19px,27px 19px,28px 19px,29px 19px,30px 19px,9px 20px,11px 20px,13px 20px,15px 20px,6px 21px,9px 21px,15px 21px,16px 21px,21px 21px,26px 21px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,15px 22px,24px 22px,25px 22px,26px 22px,27px 22px,28px 22px,29px 22px,30px 22px,24px 23px,30px 23px,24px 24px,26px 24px,28px 24px,30px 24px,3px 25px,4px 25px,5px 25px,6px 25px,7px 25px,8px 25px,9px 25px,10px 25px,11px 25px,12px 25px,13px 25px,14px 25px,15px 25px,16px 25px,17px 25px,18px 25px,19px 25px,20px 25px,21px 25px,22px 25px,23px 25px,24px 25px,26px 25px,28px 25px,30px 25px,3px 26px,24px 26px,26px 26px,28px 26px,30px 26px,3px 27px,24px 27px,26px 27px,28px 27px,30px 27px,3px 28px,24px 28px,26px 28px,28px 28px,30px 28px,3px 29px,4px 29px,5px 29px,6px 29px,7px 29px,8px 29px,9px 29px,10px 29px,11px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,23px 29px,24px 29px,26px 29px,28px 29px,30px 29px,24px 30px,26px 30px,28px 30px,30px 30px,6px 31px,11px 31px,16px 31px,21px 31px,24px 31px,30px 31px,24px 32px,25px 32px,26px 32px,27px 32px,28px 32px,29px 32px,30px 32px !important;
}

#outer #main.stats-index h2.heading:before,
#outer #main.stats-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 4px 3px,5px 3px,4px 4px,5px 4px,4px 5px,5px 5px,4px 6px,5px 6px,26px 6px,27px 6px,28px 6px,29px 6px,30px 6px,4px 7px,5px 7px,26px 7px,30px 7px,4px 8px,5px 8px,26px 8px,30px 8px,4px 9px,5px 9px,26px 9px,30px 9px,4px 10px,5px 10px,26px 10px,27px 10px,28px 10px,29px 10px,30px 10px,2px 11px,3px 11px,4px 11px,5px 11px,8px 11px,12px 11px,16px 11px,20px 11px,24px 11px,25px 11px,26px 11px,27px 11px,28px 11px,4px 12px,5px 12px,24px 12px,25px 12px,26px 12px,4px 13px,5px 13px,21px 13px,22px 13px,23px 13px,24px 13px,25px 13px,4px 14px,5px 14px,21px 14px,25px 14px,4px 15px,5px 15px,21px 15px,25px 15px,4px 16px,5px 16px,21px 16px,25px 16px,4px 17px,5px 17px,21px 17px,22px 17px,23px 17px,24px 17px,25px 17px,4px 18px,5px 18px,21px 18px,22px 18px,2px 19px,3px 19px,4px 19px,5px 19px,8px 19px,11px 19px,12px 19px,13px 19px,14px 19px,15px 19px,16px 19px,20px 19px,21px 19px,24px 19px,28px 19px,4px 20px,5px 20px,11px 20px,15px 20px,19px 20px,20px 20px,4px 21px,5px 21px,11px 21px,15px 21px,16px 21px,17px 21px,18px 21px,19px 21px,20px 21px,4px 22px,5px 22px,11px 22px,15px 22px,16px 22px,20px 22px,4px 23px,5px 23px,6px 23px,7px 23px,8px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,15px 23px,16px 23px,20px 23px,4px 24px,5px 24px,6px 24px,10px 24px,16px 24px,20px 24px,4px 25px,5px 25px,6px 25px,10px 25px,16px 25px,17px 25px,18px 25px,19px 25px,20px 25px,4px 26px,5px 26px,6px 26px,10px 26px,4px 27px,5px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,4px 28px,5px 28px,6px 28px,7px 28px,8px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,25px 28px,26px 28px,27px 28px,28px 28px,29px 28px,30px 28px,31px 28px,4px 29px,5px 29px,6px 29px,7px 29px,8px 29px,9px 29px,10px 29px,11px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,23px 29px,24px 29px,25px 29px,26px 29px,27px 29px,28px 29px,29px 29px,30px 29px,31px 29px,8px 30px,13px 30px,18px 30px,23px 30px,28px 30px,8px 31px,13px 31px,18px 31px,23px 31px,28px 31px !important;
}

#outer #main.subscriptions-index h2.heading:before,
#outer #main.subscriptions-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 4px 1px,5px 1px,28px 1px,29px 1px,3px 2px,4px 2px,8px 2px,9px 2px,10px 2px,23px 2px,24px 2px,25px 2px,29px 2px,30px 2px,2px 3px,3px 3px,7px 3px,8px 3px,15px 3px,16px 3px,17px 3px,18px 3px,25px 3px,26px 3px,30px 3px,31px 3px,2px 4px,6px 4px,7px 4px,15px 4px,16px 4px,17px 4px,18px 4px,26px 4px,27px 4px,31px 4px,5px 5px,6px 5px,15px 5px,16px 5px,17px 5px,18px 5px,27px 5px,28px 5px,5px 6px,15px 6px,16px 6px,17px 6px,18px 6px,28px 6px,4px 7px,5px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,17px 7px,18px 7px,19px 7px,20px 7px,21px 7px,28px 7px,29px 7px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,16px 8px,17px 8px,18px 8px,19px 8px,20px 8px,21px 8px,22px 8px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,16px 9px,17px 9px,18px 9px,19px 9px,20px 9px,21px 9px,22px 9px,23px 9px,9px 10px,10px 10px,11px 10px,13px 10px,14px 10px,15px 10px,16px 10px,17px 10px,18px 10px,19px 10px,20px 10px,21px 10px,22px 10px,23px 10px,24px 10px,9px 11px,10px 11px,12px 11px,13px 11px,14px 11px,15px 11px,16px 11px,17px 11px,18px 11px,19px 11px,20px 11px,21px 11px,22px 11px,23px 11px,24px 11px,8px 12px,9px 12px,10px 12px,12px 12px,13px 12px,14px 12px,15px 12px,16px 12px,17px 12px,18px 12px,19px 12px,20px 12px,21px 12px,22px 12px,23px 12px,24px 12px,25px 12px,8px 13px,9px 13px,10px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,16px 13px,17px 13px,18px 13px,19px 13px,20px 13px,21px 13px,22px 13px,23px 13px,24px 13px,25px 13px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px,17px 14px,18px 14px,19px 14px,20px 14px,21px 14px,22px 14px,23px 14px,24px 14px,25px 14px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px,16px 15px,17px 15px,18px 15px,19px 15px,20px 15px,21px 15px,22px 15px,23px 15px,24px 15px,25px 15px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px,17px 16px,18px 16px,19px 16px,20px 16px,21px 16px,22px 16px,23px 16px,24px 16px,25px 16px,26px 16px,7px 17px,8px 17px,9px 17px,10px 17px,11px 17px,12px 17px,13px 17px,14px 17px,15px 17px,16px 17px,17px 17px,18px 17px,19px 17px,20px 17px,21px 17px,22px 17px,23px 17px,24px 17px,25px 17px,26px 17px,6px 18px,7px 18px,8px 18px,9px 18px,10px 18px,11px 18px,12px 18px,13px 18px,14px 18px,15px 18px,16px 18px,17px 18px,18px 18px,19px 18px,20px 18px,21px 18px,22px 18px,23px 18px,24px 18px,25px 18px,26px 18px,27px 18px,6px 19px,7px 19px,8px 19px,9px 19px,10px 19px,11px 19px,12px 19px,13px 19px,14px 19px,15px 19px,16px 19px,17px 19px,18px 19px,19px 19px,20px 19px,21px 19px,22px 19px,23px 19px,24px 19px,25px 19px,26px 19px,27px 19px,4px 21px,5px 21px,6px 21px,7px 21px,8px 21px,9px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,15px 21px,16px 21px,17px 21px,18px 21px,19px 21px,20px 21px,21px 21px,22px 21px,23px 21px,24px 21px,25px 21px,26px 21px,27px 21px,28px 21px,29px 21px,4px 22px,5px 22px,6px 22px,7px 22px,8px 22px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,15px 22px,16px 22px,17px 22px,18px 22px,19px 22px,20px 22px,21px 22px,22px 22px,23px 22px,24px 22px,25px 22px,26px 22px,27px 22px,28px 22px,29px 22px,4px 23px,5px 23px,6px 23px,7px 23px,8px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,15px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,21px 23px,22px 23px,23px 23px,24px 23px,25px 23px,26px 23px,27px 23px,28px 23px,29px 23px,15px 25px,16px 25px,17px 25px,18px 25px,15px 26px,16px 26px,17px 26px,18px 26px,14px 27px,15px 27px,16px 27px,17px 27px,18px 27px,19px 27px,15px 28px,16px 28px,17px 28px,18px 28px,15px 29px,16px 29px,17px 29px,18px 29px !important;
}

#outer #main.downloads-show h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -14px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 46px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,24px 1px,25px 1px,1px 2px,7px 2px,22px 2px,26px 2px,1px 3px,7px 3px,15px 3px,16px 3px,17px 3px,18px 3px,22px 3px,27px 3px,1px 4px,7px 4px,14px 4px,15px 4px,19px 4px,22px 4px,28px 4px,1px 5px,7px 5px,14px 5px,15px 5px,19px 5px,22px 5px,28px 5px,1px 6px,7px 6px,14px 6px,15px 6px,19px 6px,22px 6px,28px 6px,1px 7px,7px 7px,14px 7px,15px 7px,19px 7px,22px 7px,28px 7px,1px 8px,7px 8px,15px 8px,16px 8px,17px 8px,18px 8px,22px 8px,28px 8px,1px 9px,7px 9px,22px 9px,28px 9px,1px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,16px 10px,17px 10px,18px 10px,19px 10px,20px 10px,21px 10px,28px 10px,1px 11px,28px 11px,1px 12px,28px 12px,1px 13px,28px 13px,1px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px,17px 14px,18px 14px,19px 14px,20px 14px,21px 14px,22px 14px,23px 14px,28px 14px,1px 15px,5px 15px,24px 15px,28px 15px,1px 16px,5px 16px,24px 16px,28px 16px,1px 17px,5px 17px,24px 17px,28px 17px,1px 18px,5px 18px,24px 18px,28px 18px,1px 19px,5px 19px,24px 19px,28px 19px,1px 20px,5px 20px,24px 20px,28px 20px,1px 21px,5px 21px,24px 21px,28px 21px,1px 22px,5px 22px,24px 22px,28px 22px,1px 23px,5px 23px,24px 23px,28px 23px,1px 24px,5px 24px,24px 24px,28px 24px,1px 25px,5px 25px,24px 25px,28px 25px,1px 26px,5px 26px,24px 26px,28px 26px,2px 27px,3px 27px,4px 27px,5px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,12px 27px,13px 27px,14px 27px,15px 27px,16px 27px,17px 27px,18px 27px,19px 27px,20px 27px,21px 27px,22px 27px,23px 27px,24px 27px,25px 27px,26px 27px,27px 27px !important;
}

#outer #main.works-confirm_delete h2.heading:before,
#outer #main.chapters-confirm_delete h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -17px !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 41px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,9px 2px,15px 2px,2px 3px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,21px 3px,22px 3px,1px 4px,23px 4px,1px 5px,23px 5px,1px 6px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,17px 6px,18px 6px,19px 6px,20px 6px,21px 6px,22px 6px,23px 6px,2px 7px,22px 7px,2px 8px,22px 8px,2px 9px,7px 9px,11px 9px,15px 9px,19px 9px,22px 9px,2px 10px,6px 10px,10px 10px,14px 10px,18px 10px,22px 10px,2px 11px,6px 11px,10px 11px,14px 11px,18px 11px,22px 11px,2px 12px,6px 12px,10px 12px,14px 12px,18px 12px,22px 12px,2px 13px,6px 13px,10px 13px,14px 13px,18px 13px,22px 13px,2px 14px,6px 14px,10px 14px,14px 14px,18px 14px,22px 14px,2px 15px,6px 15px,10px 15px,14px 15px,18px 15px,22px 15px,2px 16px,6px 16px,10px 16px,14px 16px,18px 16px,22px 16px,2px 17px,6px 17px,10px 17px,14px 17px,18px 17px,22px 17px,2px 18px,6px 18px,10px 18px,14px 18px,18px 18px,22px 18px,2px 19px,6px 19px,10px 19px,14px 19px,18px 19px,22px 19px,2px 20px,6px 20px,10px 20px,14px 20px,18px 20px,22px 20px,2px 21px,6px 21px,10px 21px,14px 21px,18px 21px,22px 21px,2px 22px,6px 22px,10px 22px,14px 22px,18px 22px,22px 22px,2px 23px,6px 23px,10px 23px,14px 23px,18px 23px,22px 23px,2px 24px,6px 24px,10px 24px,14px 24px,18px 24px,22px 24px,2px 25px,6px 25px,10px 25px,14px 25px,18px 25px,22px 25px,2px 26px,6px 26px,10px 26px,14px 26px,18px 26px,22px 26px,2px 27px,6px 27px,10px 27px,14px 27px,18px 27px,22px 27px,2px 28px,6px 28px,10px 28px,14px 28px,18px 28px,22px 28px,2px 29px,6px 29px,10px 29px,14px 29px,18px 29px,22px 29px,2px 30px,7px 30px,11px 30px,15px 30px,19px 30px,22px 30px,2px 31px,22px 31px,2px 32px,22px 32px,3px 33px,4px 33px,5px 33px,6px 33px,7px 33px,8px 33px,9px 33px,10px 33px,11px 33px,12px 33px,13px 33px,14px 33px,15px 33px,16px 33px,17px 33px,18px 33px,19px 33px,20px 33px,21px 33px !important;
}

#outer #main.errors h2.heading:before,
#outer #main.error-404 h2.heading:before,
#outer #main.error-500 h2.heading:before {
  flex: 0 0 auto !important;
  position: relative !important;
  top: -18px !important;
  width: 2px !important;
  height: 2px !important;
  min-width: 0 !important;
  margin: 0 50px 0 0 !important;
  background: none !important;
  background-image: none !important;
  box-shadow: 2px 4px,4px 4px,6px 4px,8px 4px,10px 4px,12px 4px,14px 4px,16px 4px,18px 4px,20px 4px,22px 4px,24px 4px,26px 4px,28px 4px,30px 4px,32px 4px,2px 6px,32px 6px,2px 8px,6px 8px,8px 8px,10px 8px,12px 8px,14px 8px,16px 8px,18px 8px,20px 8px,22px 8px,24px 8px,26px 8px,28px 8px,32px 8px,2px 10px,6px 10px,28px 10px,32px 10px,2px 12px,6px 12px,10px 12px,14px 12px,20px 12px,24px 12px,28px 12px,32px 12px,2px 14px,6px 14px,12px 14px,22px 14px,28px 14px,32px 14px,2px 16px,6px 16px,10px 16px,14px 16px,20px 16px,24px 16px,28px 16px,32px 16px,2px 18px,6px 18px,28px 18px,32px 18px,2px 20px,6px 20px,14px 20px,16px 20px,18px 20px,20px 20px,28px 20px,32px 20px,2px 22px,6px 22px,12px 22px,22px 22px,28px 22px,32px 22px,2px 24px,6px 24px,8px 24px,10px 24px,12px 24px,14px 24px,16px 24px,18px 24px,20px 24px,22px 24px,24px 24px,26px 24px,28px 24px,32px 24px,2px 26px,32px 26px,2px 28px,16px 28px,18px 28px,20px 28px,22px 28px,24px 28px,26px 28px,32px 28px,2px 30px,32px 30px,2px 32px,4px 32px,6px 32px,8px 32px,10px 32px,12px 32px,14px 32px,16px 32px,18px 32px,20px 32px,22px 32px,24px 32px,26px 32px,28px 32px,30px 32px,32px 32px !important;
}

#outer #main .pagination li.next a {
  position: relative !important;
  padding-right: 30px !important;
}

#outer #main .pagination li.next a:after {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  right: 20px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  box-shadow: 6px 4px,6px 5px,7px 5px,6px 6px,7px 6px,8px 6px,6px 7px,7px 7px,8px 7px,9px 7px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,6px 11px,7px 11px,8px 11px,9px 11px,6px 12px,7px 12px,8px 12px,6px 13px,7px 13px,6px 14px !important;
}

#outer #main .pagination li.previous a {
  position: relative !important;
  padding-left: 30px !important;
}

#outer #main .pagination li.previous a:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  box-shadow: 11px 4px,10px 5px,11px 5px,9px 6px,10px 6px,11px 6px,8px 7px,9px 7px,10px 7px,11px 7px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,8px 11px,9px 11px,10px 11px,11px 11px,9px 12px,10px 12px,11px 12px,10px 13px,11px 13px,11px 14px !important;
}

#outer #main #new_kudo {
  position: relative !important;
  display: inline-block !important;
}

#outer #main #kudo_submit {
  padding-left: 34px !important;
}

#outer #main #new_kudo:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 21px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  z-index: 2 !important;
  box-shadow: 3px 3px,4px 3px,5px 3px,6px 3px,10px 3px,11px 3px,12px 3px,13px 3px,2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,2px 5px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,13px 8px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,5px 10px,6px 10px,7px 10px,8px 10px,9px 10px,10px 10px,11px 10px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,7px 12px,8px 12px,9px 12px,8px 13px !important;
}

#outer #main #new_kudo:hover:before {
  color: #3a2a05 !important;
}

#outer #main ul.work.navigation.actions li.mark {
  position: relative !important;
}

#outer #main ul.work.navigation.actions li.mark input {
  padding-left: 30px !important;
}

#outer #main ul.work.navigation.actions li.mark button {
  box-sizing: border-box !important;
  height: 28px !important;
  line-height: 26px !important;
  vertical-align: top !important;
  padding: 0 16px 0 30px !important;
}

#outer #main ul.work.navigation.actions li.mark form {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
}

#outer #main ul.work.navigation.actions li.mark form:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -8px 0 0 !important;
  z-index: 2 !important;
}

#outer #main ul.work.navigation.actions li.mark:hover form:before {
  color: #3a2a05 !important;
}

#outer #main ul.work.navigation.actions li.mark form[action*="mark_for_later"]:before {
  box-shadow: 7px 1px,8px 1px,9px 1px,7px 2px,8px 2px,9px 2px,7px 3px,8px 3px,9px 3px,7px 4px,8px 4px,9px 4px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,7px 8px,8px 8px,9px 8px,8px 9px,2px 11px,3px 11px,13px 11px,14px 11px,2px 12px,3px 12px,13px 12px,14px 12px,2px 13px,3px 13px,13px 13px,14px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px !important;
}

#outer #main ul.work.navigation.actions li.mark form[action*="mark_as_read"]:before {
  box-shadow: 2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,2px 5px,13px 5px,2px 6px,11px 6px,12px 6px,13px 6px,2px 7px,10px 7px,11px 7px,12px 7px,13px 7px,2px 8px,10px 8px,11px 8px,13px 8px,2px 9px,4px 9px,5px 9px,9px 9px,10px 9px,13px 9px,2px 10px,4px 10px,5px 10px,6px 10px,8px 10px,9px 10px,13px 10px,2px 11px,5px 11px,6px 11px,7px 11px,8px 11px,13px 11px,2px 12px,6px 12px,7px 12px,8px 12px,13px 12px,2px 13px,13px 13px,2px 14px,13px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px !important;
}

#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos,
#outer #main p.kudos {
  position: relative !important;
  padding: 58px 16px 14px !important;
}

#outer #main p.kudos:before {
  content: "" !important;
  width: 2px !important;
  height: 2px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 14px !important;
  top: 14px !important;
  margin: 0 !important;
  display: block !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  box-shadow: 6px 6px,8px 6px,10px 6px,12px 6px,20px 6px,22px 6px,24px 6px,26px 6px,4px 8px,6px 8px,8px 8px,10px 8px,12px 8px,14px 8px,18px 8px,20px 8px,22px 8px,24px 8px,26px 8px,28px 8px,4px 10px,6px 10px,8px 10px,10px 10px,12px 10px,14px 10px,16px 10px,18px 10px,20px 10px,22px 10px,24px 10px,26px 10px,28px 10px,4px 12px,6px 12px,8px 12px,10px 12px,12px 12px,14px 12px,16px 12px,18px 12px,20px 12px,22px 12px,24px 12px,26px 12px,28px 12px,4px 14px,6px 14px,8px 14px,10px 14px,12px 14px,14px 14px,16px 14px,18px 14px,20px 14px,22px 14px,24px 14px,26px 14px,28px 14px,6px 16px,8px 16px,10px 16px,12px 16px,14px 16px,16px 16px,18px 16px,20px 16px,22px 16px,24px 16px,26px 16px,8px 18px,10px 18px,12px 18px,14px 18px,16px 18px,18px 18px,20px 18px,22px 18px,24px 18px,10px 20px,12px 20px,14px 20px,16px 20px,18px 20px,20px 20px,22px 20px,12px 22px,14px 22px,16px 22px,18px 22px,20px 22px,14px 24px,16px 24px,18px 24px,16px 26px !important;
}

#outer #main dl.stats .kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  position: static !important;
  padding: 0 !important;
}

#outer #main dl.statistics .kudos,
#outer #main dl.statistics dt.kudos,
#outer #main dl.statistics dd.kudos,
#outer #main .statistics .kudos {
  position: static !important;
}

#outer #main div.post.comment fieldset legend {
  position: relative !important;
  padding-left: 26px !important;
}

#outer #main div.post.comment fieldset legend:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 3px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,3px 3px,14px 3px,3px 4px,14px 4px,3px 5px,14px 5px,3px 6px,14px 6px,3px 7px,14px 7px,3px 8px,14px 8px,3px 9px,4px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,4px 10px,7px 10px,5px 11px,7px 11px,5px 12px,6px 12px !important;
}

#outer #main ol.index.group:empty:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  display: block !important;
  position: relative !important;
  left: -13px !important;
  margin: 28px auto 55px !important;
  box-shadow: 3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,2px 2px,24px 2px,1px 3px,25px 3px,1px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,25px 4px,1px 5px,4px 5px,22px 5px,25px 5px,1px 6px,4px 6px,7px 6px,9px 6px,11px 6px,13px 6px,15px 6px,17px 6px,22px 6px,25px 6px,1px 7px,4px 7px,22px 7px,25px 7px,1px 8px,4px 8px,7px 8px,9px 8px,11px 8px,13px 8px,22px 8px,25px 8px,1px 9px,4px 9px,22px 9px,25px 9px,1px 10px,4px 10px,7px 10px,9px 10px,22px 10px,25px 10px,1px 11px,4px 11px,22px 11px,25px 11px,1px 12px,4px 12px,7px 12px,9px 12px,22px 12px,25px 12px,1px 13px,4px 13px,22px 13px,25px 13px,1px 14px,4px 14px,7px 14px,9px 14px,11px 14px,22px 14px,25px 14px,1px 15px,4px 15px,22px 15px,25px 15px,1px 16px,4px 16px,22px 16px,25px 16px,1px 17px,5px 17px,6px 17px,7px 17px,8px 17px,9px 17px,10px 17px,11px 17px,12px 17px,13px 17px,14px 17px,15px 17px,16px 17px,17px 17px,18px 17px,19px 17px,20px 17px,21px 17px,25px 17px,1px 18px,25px 18px,1px 19px,25px 19px,1px 20px,25px 20px,1px 21px,25px 21px,1px 22px,16px 22px,17px 22px,18px 22px,19px 22px,20px 22px,21px 22px,25px 22px,1px 23px,4px 23px,5px 23px,25px 23px,1px 24px,25px 24px,1px 25px,25px 25px,1px 26px,25px 26px,2px 27px,3px 27px,4px 27px,5px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,12px 27px,13px 27px,14px 27px,15px 27px,16px 27px,17px 27px,18px 27px,19px 27px,20px 27px,21px 27px,22px 27px,23px 27px,24px 27px,2px 28px,24px 28px,2px 29px,24px 29px,2px 30px,24px 30px,2px 31px,3px 31px,4px 31px,5px 31px,6px 31px,7px 31px,8px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px !important;
}

#outer #main ol.index.group:not(:has(li)):before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  display: block !important;
  position: relative !important;
  left: -13px !important;
  margin: 28px auto 55px !important;
  box-shadow: 3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,2px 2px,24px 2px,1px 3px,25px 3px,1px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,25px 4px,1px 5px,4px 5px,22px 5px,25px 5px,1px 6px,4px 6px,7px 6px,9px 6px,11px 6px,13px 6px,15px 6px,17px 6px,22px 6px,25px 6px,1px 7px,4px 7px,22px 7px,25px 7px,1px 8px,4px 8px,7px 8px,9px 8px,11px 8px,13px 8px,22px 8px,25px 8px,1px 9px,4px 9px,22px 9px,25px 9px,1px 10px,4px 10px,7px 10px,9px 10px,22px 10px,25px 10px,1px 11px,4px 11px,22px 11px,25px 11px,1px 12px,4px 12px,7px 12px,9px 12px,22px 12px,25px 12px,1px 13px,4px 13px,22px 13px,25px 13px,1px 14px,4px 14px,7px 14px,9px 14px,11px 14px,22px 14px,25px 14px,1px 15px,4px 15px,22px 15px,25px 15px,1px 16px,4px 16px,22px 16px,25px 16px,1px 17px,5px 17px,6px 17px,7px 17px,8px 17px,9px 17px,10px 17px,11px 17px,12px 17px,13px 17px,14px 17px,15px 17px,16px 17px,17px 17px,18px 17px,19px 17px,20px 17px,21px 17px,25px 17px,1px 18px,25px 18px,1px 19px,25px 19px,1px 20px,25px 20px,1px 21px,25px 21px,1px 22px,16px 22px,17px 22px,18px 22px,19px 22px,20px 22px,21px 22px,25px 22px,1px 23px,4px 23px,5px 23px,25px 23px,1px 24px,25px 24px,1px 25px,25px 25px,1px 26px,25px 26px,2px 27px,3px 27px,4px 27px,5px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,12px 27px,13px 27px,14px 27px,15px 27px,16px 27px,17px 27px,18px 27px,19px 27px,20px 27px,21px 27px,22px 27px,23px 27px,24px 27px,2px 28px,24px 28px,2px 29px,24px 29px,2px 30px,24px 30px,2px 31px,3px 31px,4px 31px,5px 31px,6px 31px,7px 31px,8px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px !important;
}

#outer #header .menu a:hover:before,
#outer #dashboard ul.navigation.actions li a:hover:before {
  color: #3a2a05 !important;
}

#outer #footer {
  position: relative !important;
  background: #e0a800 !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 260px 0 30px !important;
  overflow: hidden !important;
}

#outer #footer ul.navigation.actions {
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 940px !important;
  margin: 0 auto !important;
  padding: 0 24px !important;
}

#outer #footer:before {
  content: "" !important;
  display: block !important;
  padding: 0 !important;
  border: 0 !important;
  background: none !important;
  position: absolute !important;
  left: 50% !important;
  top: 16px !important;
  margin-left: -442px !important;
  width: 2px !important;
  height: 2px !important;
  color: #3a2a05 !important;
  box-shadow: 878px 2px,880px 2px,232px 8px,380px 12px,194px 14px,194px 16px,194px 18px,194px 20px,194px 22px,194px 24px,296px 24px,510px 24px,512px 24px,194px 26px,296px 26px,450px 26px,640px 26px,642px 26px,644px 26px,646px 26px,194px 28px,296px 28px,636px 28px,638px 28px,640px 28px,642px 28px,644px 28px,296px 30px,634px 30px,636px 30px,638px 30px,640px 30px,194px 32px,196px 32px,296px 32px,632px 32px,634px 32px,636px 32px,638px 32px,640px 32px,194px 34px,196px 34px,198px 34px,296px 34px,630px 34px,632px 34px,634px 34px,636px 34px,638px 34px,194px 36px,196px 36px,198px 36px,296px 36px,628px 36px,630px 36px,632px 36px,634px 36px,636px 36px,194px 38px,196px 38px,198px 38px,296px 38px,628px 38px,630px 38px,632px 38px,634px 38px,636px 38px,194px 40px,196px 40px,198px 40px,296px 40px,626px 40px,628px 40px,630px 40px,632px 40px,634px 40px,636px 40px,190px 42px,194px 42px,196px 42px,198px 42px,296px 42px,300px 42px,626px 42px,628px 42px,630px 42px,632px 42px,634px 42px,286px 44px,296px 44px,300px 44px,626px 44px,628px 44px,630px 44px,632px 44px,634px 44px,198px 46px,200px 46px,202px 46px,286px 46px,296px 46px,300px 46px,626px 46px,628px 46px,630px 46px,632px 46px,634px 46px,286px 48px,296px 48px,300px 48px,626px 48px,628px 48px,630px 48px,632px 48px,634px 48px,198px 50px,200px 50px,284px 50px,286px 50px,288px 50px,290px 50px,292px 50px,294px 50px,296px 50px,298px 50px,300px 50px,626px 50px,628px 50px,630px 50px,632px 50px,634px 50px,636px 50px,200px 52px,284px 52px,286px 52px,288px 52px,290px 52px,292px 52px,294px 52px,296px 52px,298px 52px,300px 52px,628px 52px,630px 52px,632px 52px,634px 52px,636px 52px,284px 54px,286px 54px,300px 54px,302px 54px,364px 54px,378px 54px,628px 54px,630px 54px,632px 54px,634px 54px,636px 54px,196px 56px,200px 56px,364px 56px,378px 56px,630px 56px,632px 56px,634px 56px,636px 56px,638px 56px,196px 58px,200px 58px,358px 58px,364px 58px,378px 58px,632px 58px,634px 58px,636px 58px,638px 58px,640px 58px,196px 60px,200px 60px,364px 60px,378px 60px,380px 60px,634px 60px,636px 60px,638px 60px,640px 60px,642px 60px,196px 62px,198px 62px,200px 62px,202px 62px,358px 62px,364px 62px,366px 62px,370px 62px,372px 62px,378px 62px,380px 62px,636px 62px,638px 62px,640px 62px,642px 62px,644px 62px,184px 64px,186px 64px,188px 64px,190px 64px,192px 64px,196px 64px,198px 64px,200px 64px,202px 64px,364px 64px,378px 64px,380px 64px,642px 64px,644px 64px,646px 64px,648px 64px,184px 66px,186px 66px,194px 66px,198px 66px,200px 66px,202px 66px,204px 66px,358px 66px,364px 66px,370px 66px,372px 66px,378px 66px,380px 66px,522px 66px,192px 68px,198px 68px,200px 68px,202px 68px,204px 68px,180px 70px,192px 70px,194px 70px,200px 70px,202px 70px,204px 70px,206px 70px,180px 72px,192px 72px,200px 72px,202px 72px,204px 72px,206px 72px,212px 72px,214px 72px,356px 72px,358px 72px,364px 72px,370px 72px,372px 72px,374px 72px,378px 72px,380px 72px,382px 72px,448px 72px,450px 72px,26px 74px,28px 74px,172px 74px,178px 74px,180px 74px,192px 74px,194px 74px,196px 74px,200px 74px,202px 74px,208px 74px,212px 74px,214px 74px,292px 74px,294px 74px,364px 74px,370px 74px,372px 74px,378px 74px,380px 74px,382px 74px,384px 74px,522px 74px,10px 76px,12px 76px,14px 76px,16px 76px,18px 76px,20px 76px,22px 76px,26px 76px,28px 76px,30px 76px,32px 76px,202px 76px,206px 76px,208px 76px,212px 76px,214px 76px,364px 76px,370px 76px,372px 76px,374px 76px,378px 76px,380px 76px,824px 76px,2px 78px,12px 78px,22px 78px,26px 78px,28px 78px,30px 78px,32px 78px,34px 78px,36px 78px,38px 78px,208px 78px,210px 78px,212px 78px,214px 78px,296px 78px,364px 78px,370px 78px,372px 78px,374px 78px,378px 78px,386px 78px,518px 78px,520px 78px,524px 78px,526px 78px,528px 78px,530px 78px,532px 78px,534px 78px,536px 78px,538px 78px,540px 78px,542px 78px,544px 78px,548px 78px,824px 78px,26px 80px,28px 80px,32px 80px,34px 80px,36px 80px,38px 80px,40px 80px,42px 80px,44px 80px,172px 80px,174px 80px,176px 80px,178px 80px,180px 80px,182px 80px,190px 80px,200px 80px,202px 80px,204px 80px,206px 80px,290px 80px,362px 80px,370px 80px,372px 80px,382px 80px,386px 80px,514px 80px,822px 80px,824px 80px,22px 82px,26px 82px,28px 82px,36px 82px,38px 82px,40px 82px,42px 82px,44px 82px,46px 82px,48px 82px,50px 82px,52px 82px,206px 82px,208px 82px,210px 82px,212px 82px,354px 82px,362px 82px,366px 82px,382px 82px,386px 82px,394px 82px,396px 82px,514px 82px,552px 82px,822px 82px,824px 82px,22px 84px,26px 84px,28px 84px,32px 84px,36px 84px,44px 84px,46px 84px,48px 84px,50px 84px,52px 84px,54px 84px,172px 84px,194px 84px,196px 84px,200px 84px,202px 84px,204px 84px,212px 84px,214px 84px,354px 84px,362px 84px,366px 84px,368px 84px,370px 84px,372px 84px,382px 84px,386px 84px,392px 84px,394px 84px,396px 84px,514px 84px,552px 84px,824px 84px,22px 86px,26px 86px,28px 86px,32px 86px,36px 86px,40px 86px,44px 86px,46px 86px,52px 86px,54px 86px,172px 86px,194px 86px,200px 86px,202px 86px,204px 86px,206px 86px,208px 86px,348px 86px,354px 86px,362px 86px,366px 86px,372px 86px,382px 86px,386px 86px,390px 86px,392px 86px,394px 86px,396px 86px,514px 86px,710px 86px,822px 86px,824px 86px,22px 88px,26px 88px,32px 88px,36px 88px,40px 88px,44px 88px,46px 88px,54px 88px,172px 88px,194px 88px,200px 88px,204px 88px,206px 88px,208px 88px,210px 88px,212px 88px,272px 88px,300px 88px,344px 88px,354px 88px,362px 88px,366px 88px,382px 88px,386px 88px,392px 88px,394px 88px,396px 88px,514px 88px,520px 88px,522px 88px,524px 88px,526px 88px,528px 88px,530px 88px,532px 88px,534px 88px,536px 88px,538px 88px,540px 88px,542px 88px,544px 88px,546px 88px,548px 88px,824px 88px,22px 90px,26px 90px,28px 90px,36px 90px,40px 90px,44px 90px,46px 90px,50px 90px,54px 90px,172px 90px,174px 90px,194px 90px,200px 90px,204px 90px,208px 90px,212px 90px,214px 90px,268px 90px,300px 90px,344px 90px,356px 90px,362px 90px,366px 90px,368px 90px,370px 90px,372px 90px,382px 90px,386px 90px,394px 90px,396px 90px,514px 90px,518px 90px,520px 90px,522px 90px,524px 90px,528px 90px,532px 90px,538px 90px,542px 90px,544px 90px,546px 90px,548px 90px,822px 90px,824px 90px,2px 92px,12px 92px,16px 92px,22px 92px,26px 92px,28px 92px,30px 92px,32px 92px,34px 92px,36px 92px,44px 92px,50px 92px,54px 92px,172px 92px,194px 92px,196px 92px,200px 92px,204px 92px,208px 92px,212px 92px,214px 92px,284px 92px,286px 92px,354px 92px,362px 92px,366px 92px,370px 92px,372px 92px,374px 92px,382px 92px,386px 92px,394px 92px,396px 92px,514px 92px,520px 92px,522px 92px,524px 92px,528px 92px,530px 92px,532px 92px,534px 92px,536px 92px,538px 92px,542px 92px,544px 92px,822px 92px,824px 92px,2px 94px,22px 94px,26px 94px,28px 94px,34px 94px,36px 94px,38px 94px,40px 94px,44px 94px,50px 94px,54px 94px,172px 94px,180px 94px,194px 94px,200px 94px,204px 94px,208px 94px,212px 94px,214px 94px,294px 94px,296px 94px,300px 94px,362px 94px,366px 94px,382px 94px,386px 94px,394px 94px,396px 94px,514px 94px,524px 94px,528px 94px,530px 94px,532px 94px,534px 94px,536px 94px,538px 94px,540px 94px,546px 94px,822px 94px,824px 94px,2px 96px,22px 96px,26px 96px,36px 96px,42px 96px,44px 96px,46px 96px,54px 96px,204px 96px,208px 96px,212px 96px,214px 96px,354px 96px,362px 96px,366px 96px,368px 96px,370px 96px,382px 96px,386px 96px,394px 96px,396px 96px,514px 96px,520px 96px,522px 96px,524px 96px,526px 96px,528px 96px,530px 96px,532px 96px,534px 96px,536px 96px,538px 96px,540px 96px,542px 96px,544px 96px,546px 96px,548px 96px,758px 96px,762px 96px,764px 96px,766px 96px,822px 96px,824px 96px,826px 96px,2px 98px,12px 98px,22px 98px,26px 98px,36px 98px,44px 98px,46px 98px,48px 98px,50px 98px,52px 98px,54px 98px,110px 98px,112px 98px,114px 98px,116px 98px,118px 98px,120px 98px,122px 98px,124px 98px,178px 98px,180px 98px,182px 98px,184px 98px,186px 98px,188px 98px,190px 98px,192px 98px,194px 98px,196px 98px,200px 98px,202px 98px,212px 98px,214px 98px,300px 98px,362px 98px,366px 98px,370px 98px,372px 98px,374px 98px,378px 98px,382px 98px,386px 98px,394px 98px,396px 98px,514px 98px,518px 98px,520px 98px,522px 98px,524px 98px,526px 98px,528px 98px,530px 98px,532px 98px,534px 98px,536px 98px,538px 98px,542px 98px,544px 98px,546px 98px,548px 98px,750px 98px,752px 98px,758px 98px,822px 98px,824px 98px,826px 98px,2px 100px,12px 100px,16px 100px,20px 100px,22px 100px,26px 100px,28px 100px,30px 100px,34px 100px,36px 100px,44px 100px,54px 100px,168px 100px,170px 100px,172px 100px,174px 100px,176px 100px,178px 100px,180px 100px,182px 100px,184px 100px,186px 100px,188px 100px,190px 100px,192px 100px,194px 100px,196px 100px,200px 100px,202px 100px,204px 100px,206px 100px,354px 100px,362px 100px,366px 100px,382px 100px,386px 100px,394px 100px,396px 100px,514px 100px,528px 100px,534px 100px,536px 100px,538px 100px,546px 100px,746px 100px,748px 100px,750px 100px,752px 100px,758px 100px,770px 100px,822px 100px,824px 100px,826px 100px,2px 102px,12px 102px,26px 102px,28px 102px,32px 102px,34px 102px,36px 102px,38px 102px,44px 102px,54px 102px,204px 102px,206px 102px,208px 102px,210px 102px,212px 102px,214px 102px,280px 102px,286px 102px,288px 102px,292px 102px,300px 102px,362px 102px,366px 102px,382px 102px,386px 102px,394px 102px,396px 102px,514px 102px,518px 102px,520px 102px,522px 102px,524px 102px,526px 102px,528px 102px,530px 102px,532px 102px,534px 102px,536px 102px,538px 102px,540px 102px,542px 102px,544px 102px,546px 102px,548px 102px,746px 102px,748px 102px,750px 102px,752px 102px,758px 102px,760px 102px,762px 102px,766px 102px,768px 102px,770px 102px,822px 102px,824px 102px,826px 102px,2px 104px,12px 104px,22px 104px,26px 104px,34px 104px,36px 104px,38px 104px,40px 104px,42px 104px,44px 104px,46px 104px,54px 104px,210px 104px,212px 104px,214px 104px,216px 104px,300px 104px,358px 104px,394px 104px,396px 104px,514px 104px,522px 104px,526px 104px,528px 104px,530px 104px,532px 104px,534px 104px,538px 104px,542px 104px,544px 104px,546px 104px,548px 104px,746px 104px,748px 104px,822px 104px,824px 104px,826px 104px,2px 106px,12px 106px,26px 106px,30px 106px,34px 106px,36px 106px,44px 106px,46px 106px,48px 106px,50px 106px,52px 106px,54px 106px,168px 106px,170px 106px,172px 106px,174px 106px,176px 106px,188px 106px,190px 106px,192px 106px,194px 106px,196px 106px,200px 106px,202px 106px,204px 106px,206px 106px,276px 106px,284px 106px,300px 106px,354px 106px,358px 106px,360px 106px,364px 106px,366px 106px,368px 106px,370px 106px,372px 106px,374px 106px,376px 106px,378px 106px,380px 106px,384px 106px,386px 106px,394px 106px,396px 106px,514px 106px,546px 106px,822px 106px,824px 106px,826px 106px,2px 108px,12px 108px,26px 108px,34px 108px,36px 108px,40px 108px,44px 108px,54px 108px,168px 108px,170px 108px,172px 108px,178px 108px,180px 108px,182px 108px,184px 108px,186px 108px,190px 108px,192px 108px,194px 108px,196px 108px,200px 108px,202px 108px,204px 108px,206px 108px,208px 108px,210px 108px,212px 108px,348px 108px,358px 108px,360px 108px,384px 108px,386px 108px,390px 108px,392px 108px,514px 108px,520px 108px,522px 108px,524px 108px,526px 108px,528px 108px,530px 108px,532px 108px,534px 108px,538px 108px,542px 108px,548px 108px,586px 108px,746px 108px,748px 108px,754px 108px,756px 108px,758px 108px,760px 108px,762px 108px,764px 108px,766px 108px,768px 108px,770px 108px,772px 108px,774px 108px,776px 108px,778px 108px,824px 108px,826px 108px,4px 110px,6px 110px,12px 110px,20px 110px,26px 110px,28px 110px,30px 110px,32px 110px,34px 110px,36px 110px,44px 110px,48px 110px,54px 110px,168px 110px,170px 110px,176px 110px,178px 110px,180px 110px,184px 110px,186px 110px,188px 110px,194px 110px,196px 110px,200px 110px,202px 110px,212px 110px,214px 110px,216px 110px,294px 110px,300px 110px,346px 110px,354px 110px,358px 110px,360px 110px,384px 110px,386px 110px,390px 110px,392px 110px,396px 110px,514px 110px,546px 110px,548px 110px,558px 110px,568px 110px,570px 110px,572px 110px,574px 110px,576px 110px,578px 110px,580px 110px,582px 110px,584px 110px,586px 110px,744px 110px,746px 110px,748px 110px,754px 110px,756px 110px,758px 110px,760px 110px,762px 110px,764px 110px,766px 110px,768px 110px,770px 110px,772px 110px,774px 110px,776px 110px,778px 110px,824px 110px,826px 110px,2px 112px,12px 112px,26px 112px,34px 112px,36px 112px,38px 112px,40px 112px,42px 112px,44px 112px,54px 112px,168px 112px,174px 112px,176px 112px,178px 112px,180px 112px,184px 112px,186px 112px,188px 112px,194px 112px,200px 112px,202px 112px,206px 112px,208px 112px,210px 112px,214px 112px,216px 112px,358px 112px,360px 112px,384px 112px,386px 112px,390px 112px,392px 112px,396px 112px,398px 112px,514px 112px,520px 112px,524px 112px,528px 112px,532px 112px,538px 112px,540px 112px,542px 112px,544px 112px,546px 112px,556px 112px,558px 112px,586px 112px,740px 112px,742px 112px,744px 112px,746px 112px,748px 112px,824px 112px,826px 112px,16px 114px,26px 114px,34px 114px,36px 114px,44px 114px,46px 114px,48px 114px,50px 114px,52px 114px,54px 114px,168px 114px,172px 114px,174px 114px,176px 114px,178px 114px,180px 114px,184px 114px,186px 114px,188px 114px,190px 114px,200px 114px,204px 114px,206px 114px,210px 114px,212px 114px,216px 114px,300px 114px,358px 114px,360px 114px,384px 114px,386px 114px,390px 114px,392px 114px,396px 114px,398px 114px,514px 114px,528px 114px,552px 114px,554px 114px,556px 114px,558px 114px,560px 114px,562px 114px,564px 114px,566px 114px,568px 114px,570px 114px,572px 114px,574px 114px,576px 114px,578px 114px,580px 114px,582px 114px,584px 114px,586px 114px,588px 114px,590px 114px,592px 114px,594px 114px,596px 114px,738px 114px,740px 114px,742px 114px,744px 114px,746px 114px,748px 114px,824px 114px,826px 114px,2px 116px,12px 116px,26px 116px,34px 116px,44px 116px,52px 116px,54px 116px,130px 116px,168px 116px,172px 116px,174px 116px,176px 116px,178px 116px,180px 116px,184px 116px,186px 116px,188px 116px,190px 116px,196px 116px,200px 116px,204px 116px,206px 116px,210px 116px,212px 116px,216px 116px,340px 116px,358px 116px,360px 116px,366px 116px,370px 116px,374px 116px,378px 116px,384px 116px,386px 116px,390px 116px,392px 116px,396px 116px,398px 116px,534px 116px,598px 116px,736px 116px,738px 116px,740px 116px,742px 116px,744px 116px,746px 116px,748px 116px,754px 116px,760px 116px,766px 116px,768px 116px,770px 116px,776px 116px,778px 116px,824px 116px,826px 116px,2px 118px,12px 118px,20px 118px,26px 118px,28px 118px,30px 118px,32px 118px,34px 118px,44px 118px,48px 118px,54px 118px,168px 118px,172px 118px,174px 118px,176px 118px,178px 118px,180px 118px,190px 118px,194px 118px,200px 118px,204px 118px,206px 118px,210px 118px,212px 118px,216px 118px,340px 118px,358px 118px,360px 118px,384px 118px,386px 118px,390px 118px,392px 118px,396px 118px,398px 118px,532px 118px,534px 118px,538px 118px,598px 118px,736px 118px,738px 118px,740px 118px,742px 118px,744px 118px,746px 118px,748px 118px,824px 118px,826px 118px,12px 120px,26px 120px,34px 120px,36px 120px,38px 120px,40px 120px,42px 120px,44px 120px,54px 120px,168px 120px,172px 120px,174px 120px,176px 120px,178px 120px,180px 120px,182px 120px,184px 120px,186px 120px,188px 120px,190px 120px,196px 120px,200px 120px,204px 120px,206px 120px,212px 120px,216px 120px,288px 120px,300px 120px,340px 120px,358px 120px,360px 120px,384px 120px,386px 120px,390px 120px,392px 120px,396px 120px,398px 120px,520px 120px,522px 120px,524px 120px,526px 120px,528px 120px,530px 120px,532px 120px,534px 120px,536px 120px,538px 120px,562px 120px,570px 120px,578px 120px,586px 120px,598px 120px,736px 120px,740px 120px,742px 120px,744px 120px,746px 120px,748px 120px,754px 120px,756px 120px,824px 120px,826px 120px,2px 122px,26px 122px,34px 122px,36px 122px,42px 122px,44px 122px,46px 122px,48px 122px,52px 122px,54px 122px,168px 122px,174px 122px,176px 122px,178px 122px,180px 122px,182px 122px,184px 122px,186px 122px,188px 122px,194px 122px,200px 122px,204px 122px,206px 122px,208px 122px,210px 122px,212px 122px,216px 122px,284px 122px,340px 122px,358px 122px,360px 122px,384px 122px,386px 122px,390px 122px,392px 122px,396px 122px,398px 122px,514px 122px,520px 122px,522px 122px,526px 122px,528px 122px,530px 122px,532px 122px,536px 122px,598px 122px,736px 122px,738px 122px,740px 122px,742px 122px,746px 122px,748px 122px,824px 122px,826px 122px,6px 124px,26px 124px,30px 124px,34px 124px,44px 124px,50px 124px,52px 124px,54px 124px,168px 124px,170px 124px,176px 124px,178px 124px,180px 124px,182px 124px,184px 124px,186px 124px,188px 124px,192px 124px,194px 124px,196px 124px,200px 124px,204px 124px,206px 124px,208px 124px,210px 124px,216px 124px,304px 124px,340px 124px,358px 124px,360px 124px,384px 124px,386px 124px,390px 124px,392px 124px,396px 124px,398px 124px,520px 124px,522px 124px,524px 124px,532px 124px,536px 124px,538px 124px,544px 124px,554px 124px,562px 124px,586px 124px,598px 124px,736px 124px,738px 124px,740px 124px,742px 124px,744px 124px,746px 124px,748px 124px,750px 124px,824px 124px,826px 124px,20px 126px,26px 126px,34px 126px,44px 126px,48px 126px,52px 126px,54px 126px,168px 126px,170px 126px,172px 126px,178px 126px,180px 126px,182px 126px,184px 126px,186px 126px,190px 126px,192px 126px,194px 126px,200px 126px,202px 126px,206px 126px,208px 126px,210px 126px,214px 126px,216px 126px,300px 126px,358px 126px,360px 126px,384px 126px,386px 126px,390px 126px,392px 126px,396px 126px,398px 126px,514px 126px,526px 126px,528px 126px,534px 126px,536px 126px,538px 126px,554px 126px,562px 126px,598px 126px,640px 126px,736px 126px,738px 126px,740px 126px,742px 126px,744px 126px,746px 126px,748px 126px,750px 126px,754px 126px,756px 126px,758px 126px,760px 126px,762px 126px,766px 126px,768px 126px,776px 126px,778px 126px,824px 126px,826px 126px,6px 128px,12px 128px,16px 128px,20px 128px,24px 128px,26px 128px,28px 128px,30px 128px,32px 128px,34px 128px,36px 128px,42px 128px,44px 128px,48px 128px,52px 128px,54px 128px,168px 128px,170px 128px,172px 128px,174px 128px,188px 128px,190px 128px,192px 128px,194px 128px,200px 128px,202px 128px,204px 128px,212px 128px,214px 128px,216px 128px,294px 128px,314px 128px,358px 128px,360px 128px,366px 128px,370px 128px,374px 128px,378px 128px,384px 128px,386px 128px,390px 128px,392px 128px,396px 128px,398px 128px,520px 128px,522px 128px,524px 128px,526px 128px,528px 128px,532px 128px,536px 128px,538px 128px,540px 128px,544px 128px,598px 128px,602px 128px,736px 128px,738px 128px,740px 128px,742px 128px,744px 128px,746px 128px,748px 128px,750px 128px,824px 128px,826px 128px,20px 130px,24px 130px,26px 130px,34px 130px,36px 130px,38px 130px,40px 130px,42px 130px,44px 130px,52px 130px,54px 130px,168px 130px,172px 130px,174px 130px,182px 130px,188px 130px,190px 130px,192px 130px,194px 130px,200px 130px,202px 130px,204px 130px,206px 130px,208px 130px,210px 130px,212px 130px,214px 130px,216px 130px,270px 130px,288px 130px,290px 130px,294px 130px,300px 130px,304px 130px,306px 130px,308px 130px,340px 130px,358px 130px,360px 130px,384px 130px,386px 130px,390px 130px,392px 130px,396px 130px,398px 130px,520px 130px,522px 130px,528px 130px,544px 130px,570px 130px,578px 130px,586px 130px,592px 130px,594px 130px,598px 130px,738px 130px,740px 130px,742px 130px,744px 130px,746px 130px,748px 130px,750px 130px,754px 130px,760px 130px,824px 130px,826px 130px,20px 132px,24px 132px,26px 132px,34px 132px,44px 132px,46px 132px,48px 132px,50px 132px,52px 132px,54px 132px,206px 132px,208px 132px,210px 132px,212px 132px,214px 132px,216px 132px,262px 132px,264px 132px,266px 132px,306px 132px,308px 132px,346px 132px,358px 132px,360px 132px,384px 132px,386px 132px,390px 132px,392px 132px,396px 132px,398px 132px,528px 132px,530px 132px,532px 132px,534px 132px,536px 132px,538px 132px,544px 132px,554px 132px,562px 132px,598px 132px,736px 132px,738px 132px,740px 132px,742px 132px,744px 132px,746px 132px,748px 132px,750px 132px,824px 132px,826px 132px,20px 134px,24px 134px,26px 134px,34px 134px,44px 134px,52px 134px,54px 134px,182px 134px,200px 134px,202px 134px,214px 134px,340px 134px,358px 134px,360px 134px,364px 134px,366px 134px,370px 134px,374px 134px,378px 134px,384px 134px,386px 134px,390px 134px,392px 134px,396px 134px,398px 134px,514px 134px,522px 134px,526px 134px,528px 134px,530px 134px,532px 134px,534px 134px,536px 134px,538px 134px,598px 134px,736px 134px,738px 134px,740px 134px,742px 134px,744px 134px,746px 134px,750px 134px,790px 134px,824px 134px,826px 134px,16px 136px,20px 136px,24px 136px,26px 136px,28px 136px,30px 136px,32px 136px,34px 136px,44px 136px,52px 136px,54px 136px,168px 136px,172px 136px,180px 136px,182px 136px,190px 136px,194px 136px,196px 136px,200px 136px,202px 136px,204px 136px,206px 136px,208px 136px,210px 136px,278px 136px,280px 136px,282px 136px,340px 136px,358px 136px,360px 136px,384px 136px,386px 136px,390px 136px,392px 136px,396px 136px,398px 136px,420px 136px,468px 136px,526px 136px,528px 136px,532px 136px,534px 136px,536px 136px,538px 136px,540px 136px,544px 136px,570px 136px,578px 136px,586px 136px,598px 136px,736px 136px,738px 136px,740px 136px,742px 136px,744px 136px,746px 136px,748px 136px,750px 136px,754px 136px,760px 136px,762px 136px,764px 136px,768px 136px,772px 136px,776px 136px,778px 136px,780px 136px,790px 136px,796px 136px,824px 136px,826px 136px,20px 138px,24px 138px,26px 138px,32px 138px,34px 138px,36px 138px,38px 138px,40px 138px,42px 138px,44px 138px,52px 138px,54px 138px,172px 138px,182px 138px,200px 138px,202px 138px,206px 138px,208px 138px,210px 138px,212px 138px,214px 138px,300px 138px,308px 138px,354px 138px,358px 138px,360px 138px,384px 138px,386px 138px,390px 138px,392px 138px,396px 138px,398px 138px,520px 138px,536px 138px,544px 138px,548px 138px,554px 138px,562px 138px,570px 138px,578px 138px,586px 138px,594px 138px,598px 138px,736px 138px,738px 138px,742px 138px,744px 138px,746px 138px,748px 138px,750px 138px,788px 138px,790px 138px,824px 138px,826px 138px,20px 140px,24px 140px,26px 140px,34px 140px,42px 140px,44px 140px,46px 140px,48px 140px,50px 140px,52px 140px,54px 140px,168px 140px,172px 140px,190px 140px,200px 140px,202px 140px,206px 140px,208px 140px,210px 140px,214px 140px,294px 140px,340px 140px,358px 140px,360px 140px,364px 140px,366px 140px,374px 140px,378px 140px,384px 140px,386px 140px,390px 140px,392px 140px,396px 140px,398px 140px,514px 140px,526px 140px,528px 140px,532px 140px,536px 140px,538px 140px,544px 140px,598px 140px,736px 140px,738px 140px,740px 140px,742px 140px,744px 140px,748px 140px,750px 140px,758px 140px,760px 140px,762px 140px,764px 140px,766px 140px,768px 140px,770px 140px,772px 140px,774px 140px,776px 140px,778px 140px,790px 140px,824px 140px,826px 140px,6px 142px,20px 142px,24px 142px,26px 142px,34px 142px,38px 142px,44px 142px,52px 142px,54px 142px,136px 142px,138px 142px,144px 142px,146px 142px,152px 142px,156px 142px,162px 142px,168px 142px,182px 142px,200px 142px,202px 142px,204px 142px,206px 142px,208px 142px,210px 142px,214px 142px,262px 142px,278px 142px,300px 142px,340px 142px,346px 142px,354px 142px,358px 142px,360px 142px,384px 142px,386px 142px,390px 142px,392px 142px,396px 142px,398px 142px,520px 142px,522px 142px,524px 142px,526px 142px,528px 142px,530px 142px,532px 142px,534px 142px,536px 142px,538px 142px,540px 142px,544px 142px,598px 142px,736px 142px,738px 142px,742px 142px,744px 142px,746px 142px,748px 142px,750px 142px,790px 142px,824px 142px,826px 142px,10px 144px,20px 144px,24px 144px,26px 144px,32px 144px,34px 144px,44px 144px,52px 144px,54px 144px,80px 144px,168px 144px,172px 144px,182px 144px,190px 144px,200px 144px,202px 144px,204px 144px,206px 144px,208px 144px,210px 144px,212px 144px,214px 144px,340px 144px,358px 144px,360px 144px,384px 144px,386px 144px,390px 144px,392px 144px,396px 144px,398px 144px,522px 144px,532px 144px,536px 144px,544px 144px,598px 144px,736px 144px,738px 144px,740px 144px,742px 144px,744px 144px,746px 144px,748px 144px,750px 144px,758px 144px,766px 144px,774px 144px,778px 144px,788px 144px,790px 144px,824px 144px,826px 144px,828px 144px,842px 144px,2px 146px,4px 146px,6px 146px,10px 146px,12px 146px,20px 146px,24px 146px,26px 146px,28px 146px,30px 146px,32px 146px,34px 146px,36px 146px,38px 146px,42px 146px,44px 146px,52px 146px,54px 146px,58px 146px,138px 146px,140px 146px,146px 146px,148px 146px,152px 146px,156px 146px,158px 146px,160px 146px,162px 146px,168px 146px,172px 146px,176px 146px,180px 146px,182px 146px,186px 146px,188px 146px,190px 146px,200px 146px,202px 146px,206px 146px,208px 146px,210px 146px,212px 146px,214px 146px,242px 146px,244px 146px,246px 146px,248px 146px,250px 146px,252px 146px,254px 146px,256px 146px,258px 146px,260px 146px,262px 146px,264px 146px,266px 146px,268px 146px,270px 146px,272px 146px,274px 146px,276px 146px,278px 146px,280px 146px,282px 146px,284px 146px,286px 146px,288px 146px,290px 146px,292px 146px,294px 146px,296px 146px,298px 146px,300px 146px,302px 146px,304px 146px,306px 146px,308px 146px,340px 146px,358px 146px,360px 146px,366px 146px,370px 146px,374px 146px,384px 146px,386px 146px,390px 146px,392px 146px,396px 146px,398px 146px,544px 146px,554px 146px,562px 146px,570px 146px,578px 146px,586px 146px,594px 146px,598px 146px,736px 146px,738px 146px,740px 146px,742px 146px,744px 146px,746px 146px,748px 146px,750px 146px,790px 146px,796px 146px,806px 146px,10px 148px,20px 148px,24px 148px,26px 148px,34px 148px,40px 148px,42px 148px,44px 148px,46px 148px,48px 148px,50px 148px,52px 148px,54px 148px,72px 148px,76px 148px,78px 148px,82px 148px,166px 148px,168px 148px,172px 148px,180px 148px,182px 148px,190px 148px,194px 148px,200px 148px,202px 148px,206px 148px,208px 148px,210px 148px,214px 148px,234px 148px,240px 148px,242px 148px,308px 148px,318px 148px,324px 148px,340px 148px,346px 148px,358px 148px,360px 148px,370px 148px,374px 148px,384px 148px,386px 148px,390px 148px,392px 148px,396px 148px,398px 148px,402px 148px,404px 148px,406px 148px,408px 148px,410px 148px,412px 148px,414px 148px,416px 148px,418px 148px,420px 148px,422px 148px,424px 148px,426px 148px,428px 148px,430px 148px,432px 148px,446px 148px,466px 148px,472px 148px,532px 148px,544px 148px,598px 148px,632px 148px,682px 148px,690px 148px,704px 148px,708px 148px,718px 148px,722px 148px,736px 148px,740px 148px,742px 148px,744px 148px,746px 148px,750px 148px,754px 148px,756px 148px,760px 148px,764px 148px,770px 148px,776px 148px,780px 148px,790px 148px,10px 150px,14px 150px,16px 150px,20px 150px,24px 150px,26px 150px,34px 150px,42px 150px,44px 150px,52px 150px,54px 150px,68px 150px,70px 150px,72px 150px,74px 150px,76px 150px,78px 150px,80px 150px,82px 150px,94px 150px,166px 150px,172px 150px,182px 150px,190px 150px,194px 150px,200px 150px,202px 150px,204px 150px,206px 150px,208px 150px,210px 150px,214px 150px,226px 150px,240px 150px,308px 150px,340px 150px,358px 150px,360px 150px,384px 150px,386px 150px,390px 150px,392px 150px,396px 150px,398px 150px,522px 150px,532px 150px,536px 150px,544px 150px,554px 150px,562px 150px,570px 150px,578px 150px,586px 150px,598px 150px,618px 150px,724px 150px,736px 150px,738px 150px,740px 150px,742px 150px,744px 150px,746px 150px,748px 150px,750px 150px,790px 150px,810px 150px,812px 150px,844px 150px,846px 150px,848px 150px,850px 150px,852px 150px,854px 150px,856px 150px,858px 150px,860px 150px,862px 150px,864px 150px,866px 150px,868px 150px,870px 150px,872px 150px,878px 150px,10px 152px,20px 152px,24px 152px,26px 152px,34px 152px,42px 152px,44px 152px,52px 152px,54px 152px,62px 152px,68px 152px,70px 152px,72px 152px,74px 152px,76px 152px,78px 152px,80px 152px,82px 152px,86px 152px,88px 152px,102px 152px,136px 152px,142px 152px,146px 152px,152px 152px,172px 152px,182px 152px,190px 152px,194px 152px,196px 152px,200px 152px,202px 152px,204px 152px,206px 152px,208px 152px,210px 152px,212px 152px,214px 152px,240px 152px,248px 152px,254px 152px,262px 152px,264px 152px,266px 152px,272px 152px,274px 152px,276px 152px,278px 152px,280px 152px,284px 152px,286px 152px,288px 152px,290px 152px,296px 152px,308px 152px,314px 152px,318px 152px,340px 152px,358px 152px,360px 152px,384px 152px,386px 152px,390px 152px,392px 152px,396px 152px,398px 152px,506px 152px,536px 152px,544px 152px,554px 152px,562px 152px,570px 152px,578px 152px,586px 152px,594px 152px,598px 152px,644px 152px,662px 152px,736px 152px,738px 152px,740px 152px,742px 152px,744px 152px,746px 152px,750px 152px,790px 152px,804px 152px,806px 152px,808px 152px,10px 154px,16px 154px,18px 154px,20px 154px,24px 154px,26px 154px,28px 154px,30px 154px,32px 154px,34px 154px,42px 154px,44px 154px,52px 154px,54px 154px,166px 154px,172px 154px,190px 154px,194px 154px,200px 154px,202px 154px,206px 154px,208px 154px,210px 154px,212px 154px,214px 154px,236px 154px,240px 154px,248px 154px,254px 154px,256px 154px,260px 154px,268px 154px,276px 154px,284px 154px,296px 154px,308px 154px,314px 154px,320px 154px,340px 154px,358px 154px,360px 154px,366px 154px,370px 154px,374px 154px,378px 154px,384px 154px,386px 154px,390px 154px,392px 154px,396px 154px,398px 154px,496px 154px,520px 154px,522px 154px,526px 154px,528px 154px,530px 154px,532px 154px,534px 154px,544px 154px,598px 154px,628px 154px,632px 154px,676px 154px,678px 154px,682px 154px,688px 154px,736px 154px,738px 154px,740px 154px,742px 154px,744px 154px,746px 154px,748px 154px,750px 154px,790px 154px,800px 154px,802px 154px,818px 154px,824px 154px,826px 154px,828px 154px,834px 154px,10px 156px,20px 156px,24px 156px,26px 156px,32px 156px,34px 156px,36px 156px,38px 156px,40px 156px,42px 156px,44px 156px,46px 156px,48px 156px,50px 156px,52px 156px,54px 156px,76px 156px,78px 156px,80px 156px,82px 156px,84px 156px,86px 156px,88px 156px,90px 156px,92px 156px,94px 156px,96px 156px,100px 156px,146px 156px,154px 156px,156px 156px,158px 156px,160px 156px,162px 156px,172px 156px,182px 156px,190px 156px,194px 156px,200px 156px,202px 156px,206px 156px,210px 156px,214px 156px,220px 156px,236px 156px,240px 156px,248px 156px,254px 156px,256px 156px,260px 156px,268px 156px,276px 156px,284px 156px,286px 156px,296px 156px,308px 156px,314px 156px,320px 156px,322px 156px,340px 156px,358px 156px,360px 156px,384px 156px,386px 156px,390px 156px,392px 156px,396px 156px,398px 156px,404px 156px,410px 156px,416px 156px,418px 156px,424px 156px,430px 156px,466px 156px,510px 156px,522px 156px,524px 156px,526px 156px,528px 156px,532px 156px,536px 156px,544px 156px,570px 156px,598px 156px,622px 156px,632px 156px,676px 156px,696px 156px,704px 156px,708px 156px,726px 156px,736px 156px,738px 156px,740px 156px,742px 156px,744px 156px,746px 156px,748px 156px,750px 156px,790px 156px,808px 156px,810px 156px,812px 156px,816px 156px,818px 156px,824px 156px,826px 156px,828px 156px,834px 156px,836px 156px,838px 156px,840px 156px,842px 156px,844px 156px,846px 156px,848px 156px,850px 156px,852px 156px,854px 156px,856px 156px,860px 156px,862px 156px,864px 156px,866px 156px,870px 156px,872px 156px,878px 156px,880px 156px,10px 158px,20px 158px,24px 158px,34px 158px,42px 158px,44px 158px,50px 158px,52px 158px,54px 158px,62px 158px,64px 158px,66px 158px,68px 158px,70px 158px,72px 158px,74px 158px,76px 158px,78px 158px,80px 158px,82px 158px,84px 158px,86px 158px,88px 158px,90px 158px,92px 158px,94px 158px,96px 158px,100px 158px,102px 158px,104px 158px,106px 158px,108px 158px,166px 158px,168px 158px,172px 158px,176px 158px,180px 158px,182px 158px,184px 158px,186px 158px,188px 158px,190px 158px,194px 158px,200px 158px,202px 158px,204px 158px,206px 158px,208px 158px,210px 158px,214px 158px,220px 158px,228px 158px,236px 158px,240px 158px,248px 158px,250px 158px,252px 158px,254px 158px,260px 158px,268px 158px,276px 158px,284px 158px,286px 158px,288px 158px,290px 158px,296px 158px,308px 158px,314px 158px,318px 158px,320px 158px,328px 158px,340px 158px,346px 158px,358px 158px,360px 158px,384px 158px,386px 158px,390px 158px,392px 158px,396px 158px,398px 158px,468px 158px,520px 158px,522px 158px,524px 158px,526px 158px,528px 158px,530px 158px,532px 158px,534px 158px,536px 158px,538px 158px,540px 158px,544px 158px,598px 158px,628px 158px,664px 158px,674px 158px,678px 158px,682px 158px,718px 158px,736px 158px,738px 158px,740px 158px,742px 158px,744px 158px,746px 158px,748px 158px,750px 158px,756px 158px,762px 158px,764px 158px,772px 158px,780px 158px,790px 158px,802px 158px,804px 158px,806px 158px,808px 158px,810px 158px,812px 158px,854px 158px,856px 158px,860px 158px,862px 158px,864px 158px,872px 158px,878px 158px,880px 158px,14px 160px,20px 160px,24px 160px,34px 160px,38px 160px,42px 160px,44px 160px,52px 160px,54px 160px,58px 160px,62px 160px,70px 160px,78px 160px,86px 160px,94px 160px,96px 160px,100px 160px,104px 160px,108px 160px,110px 160px,114px 160px,166px 160px,172px 160px,180px 160px,182px 160px,190px 160px,194px 160px,200px 160px,202px 160px,204px 160px,206px 160px,208px 160px,210px 160px,212px 160px,214px 160px,226px 160px,230px 160px,234px 160px,236px 160px,240px 160px,248px 160px,254px 160px,260px 160px,268px 160px,276px 160px,284px 160px,296px 160px,308px 160px,322px 160px,326px 160px,328px 160px,330px 160px,334px 160px,340px 160px,348px 160px,358px 160px,360px 160px,366px 160px,370px 160px,374px 160px,378px 160px,384px 160px,386px 160px,390px 160px,392px 160px,396px 160px,398px 160px,404px 160px,410px 160px,416px 160px,418px 160px,424px 160px,430px 160px,442px 160px,452px 160px,454px 160px,462px 160px,466px 160px,470px 160px,472px 160px,508px 160px,520px 160px,522px 160px,524px 160px,526px 160px,528px 160px,530px 160px,532px 160px,534px 160px,536px 160px,538px 160px,540px 160px,544px 160px,548px 160px,554px 160px,562px 160px,578px 160px,586px 160px,594px 160px,598px 160px,610px 160px,618px 160px,622px 160px,666px 160px,670px 160px,672px 160px,676px 160px,680px 160px,682px 160px,690px 160px,696px 160px,700px 160px,704px 160px,736px 160px,738px 160px,740px 160px,742px 160px,744px 160px,746px 160px,748px 160px,750px 160px,790px 160px,796px 160px,800px 160px,802px 160px,816px 160px,818px 160px,820px 160px,822px 160px,824px 160px,826px 160px,828px 160px,830px 160px,832px 160px,834px 160px,836px 160px,838px 160px,10px 162px,20px 162px,24px 162px,26px 162px,32px 162px,34px 162px,42px 162px,44px 162px,48px 162px,52px 162px,54px 162px,62px 162px,70px 162px,78px 162px,86px 162px,90px 162px,94px 162px,96px 162px,100px 162px,104px 162px,108px 162px,112px 162px,114px 162px,116px 162px,142px 162px,148px 162px,166px 162px,172px 162px,180px 162px,182px 162px,190px 162px,194px 162px,200px 162px,202px 162px,206px 162px,208px 162px,210px 162px,214px 162px,220px 162px,222px 162px,224px 162px,228px 162px,232px 162px,236px 162px,240px 162px,248px 162px,254px 162px,260px 162px,268px 162px,276px 162px,284px 162px,296px 162px,308px 162px,314px 162px,320px 162px,328px 162px,330px 162px,334px 162px,340px 162px,346px 162px,358px 162px,360px 162px,384px 162px,386px 162px,390px 162px,392px 162px,396px 162px,398px 162px,450px 162px,452px 162px,454px 162px,458px 162px,460px 162px,464px 162px,466px 162px,468px 162px,510px 162px,520px 162px,522px 162px,524px 162px,526px 162px,530px 162px,544px 162px,598px 162px,612px 162px,624px 162px,628px 162px,726px 162px,730px 162px,736px 162px,738px 162px,740px 162px,742px 162px,744px 162px,746px 162px,750px 162px,790px 162px,808px 162px,810px 162px,812px 162px,816px 162px,818px 162px,820px 162px,822px 162px,824px 162px,826px 162px,828px 162px,830px 162px,832px 162px,834px 162px,836px 162px,838px 162px,840px 162px,842px 162px,844px 162px,846px 162px,848px 162px,850px 162px,852px 162px,854px 162px,856px 162px,858px 162px,860px 162px,862px 162px,864px 162px,866px 162px,868px 162px,870px 162px,872px 162px,874px 162px,876px 162px,878px 162px,880px 162px,4px 164px,6px 164px,10px 164px,14px 164px,20px 164px,24px 164px,26px 164px,28px 164px,30px 164px,32px 164px,34px 164px,36px 164px,38px 164px,40px 164px,42px 164px,44px 164px,52px 164px,54px 164px,62px 164px,70px 164px,78px 164px,86px 164px,94px 164px,96px 164px,100px 164px,104px 164px,108px 164px,112px 164px,116px 164px,166px 164px,168px 164px,172px 164px,180px 164px,182px 164px,190px 164px,194px 164px,200px 164px,202px 164px,206px 164px,210px 164px,214px 164px,234px 164px,236px 164px,240px 164px,248px 164px,254px 164px,262px 164px,264px 164px,266px 164px,276px 164px,284px 164px,286px 164px,288px 164px,290px 164px,296px 164px,298px 164px,300px 164px,302px 164px,308px 164px,328px 164px,330px 164px,334px 164px,340px 164px,358px 164px,360px 164px,384px 164px,386px 164px,390px 164px,392px 164px,396px 164px,398px 164px,440px 164px,446px 164px,448px 164px,450px 164px,452px 164px,454px 164px,456px 164px,504px 164px,520px 164px,522px 164px,544px 164px,554px 164px,556px 164px,562px 164px,578px 164px,586px 164px,598px 164px,604px 164px,606px 164px,622px 164px,626px 164px,658px 164px,660px 164px,662px 164px,664px 164px,666px 164px,668px 164px,670px 164px,672px 164px,674px 164px,676px 164px,678px 164px,680px 164px,682px 164px,684px 164px,686px 164px,688px 164px,690px 164px,692px 164px,694px 164px,696px 164px,698px 164px,700px 164px,702px 164px,724px 164px,728px 164px,736px 164px,738px 164px,740px 164px,742px 164px,744px 164px,746px 164px,748px 164px,750px 164px,764px 164px,776px 164px,778px 164px,780px 164px,790px 164px,808px 164px,810px 164px,850px 164px,852px 164px,854px 164px,856px 164px,858px 164px,860px 164px,862px 164px,864px 164px,866px 164px,868px 164px,870px 164px,872px 164px,874px 164px,876px 164px,878px 164px,880px 164px,10px 166px,20px 166px,24px 166px,32px 166px,34px 166px,42px 166px,44px 166px,46px 166px,48px 166px,50px 166px,52px 166px,54px 166px,62px 166px,70px 166px,78px 166px,86px 166px,94px 166px,96px 166px,100px 166px,104px 166px,108px 166px,112px 166px,116px 166px,136px 166px,140px 166px,142px 166px,148px 166px,150px 166px,152px 166px,154px 166px,156px 166px,158px 166px,162px 166px,166px 166px,172px 166px,180px 166px,182px 166px,190px 166px,194px 166px,200px 166px,202px 166px,204px 166px,206px 166px,208px 166px,210px 166px,212px 166px,214px 166px,234px 166px,236px 166px,240px 166px,308px 166px,316px 166px,318px 166px,330px 166px,332px 166px,334px 166px,336px 166px,340px 166px,358px 166px,360px 166px,366px 166px,370px 166px,378px 166px,380px 166px,384px 166px,386px 166px,390px 166px,392px 166px,396px 166px,398px 166px,404px 166px,406px 166px,410px 166px,416px 166px,418px 166px,424px 166px,430px 166px,440px 166px,446px 166px,448px 166px,450px 166px,452px 166px,454px 166px,506px 166px,510px 166px,522px 166px,526px 166px,528px 166px,530px 166px,532px 166px,536px 166px,544px 166px,570px 166px,598px 166px,604px 166px,606px 166px,608px 166px,612px 166px,614px 166px,616px 166px,620px 166px,624px 166px,626px 166px,652px 166px,654px 166px,716px 166px,720px 166px,722px 166px,724px 166px,726px 166px,730px 166px,736px 166px,738px 166px,740px 166px,742px 166px,744px 166px,746px 166px,748px 166px,750px 166px,784px 166px,786px 166px,790px 166px,818px 166px,820px 166px,20px 168px,24px 168px,32px 168px,34px 168px,42px 168px,52px 168px,62px 168px,70px 168px,78px 168px,86px 168px,94px 168px,96px 168px,100px 168px,104px 168px,108px 168px,112px 168px,116px 168px,166px 168px,172px 168px,180px 168px,182px 168px,190px 168px,194px 168px,200px 168px,202px 168px,204px 168px,206px 168px,208px 168px,210px 168px,212px 168px,214px 168px,218px 168px,220px 168px,222px 168px,224px 168px,226px 168px,228px 168px,234px 168px,236px 168px,240px 168px,308px 168px,314px 168px,316px 168px,318px 168px,320px 168px,322px 168px,324px 168px,326px 168px,334px 168px,336px 168px,340px 168px,358px 168px,360px 168px,384px 168px,386px 168px,390px 168px,392px 168px,396px 168px,398px 168px,446px 168px,448px 168px,450px 168px,452px 168px,454px 168px,460px 168px,462px 168px,508px 168px,520px 168px,534px 168px,536px 168px,538px 168px,544px 168px,598px 168px,602px 168px,604px 168px,606px 168px,608px 168px,610px 168px,614px 168px,616px 168px,618px 168px,620px 168px,648px 168px,650px 168px,706px 168px,708px 168px,710px 168px,714px 168px,718px 168px,720px 168px,722px 168px,724px 168px,728px 168px,730px 168px,732px 168px,736px 168px,738px 168px,740px 168px,742px 168px,744px 168px,746px 168px,748px 168px,750px 168px,754px 168px,760px 168px,766px 168px,784px 168px,786px 168px,790px 168px,806px 168px,808px 168px,810px 168px,812px 168px,816px 168px,818px 168px,820px 168px,822px 168px,824px 168px,826px 168px,828px 168px,830px 168px,832px 168px,834px 168px,836px 168px,838px 168px,840px 168px,842px 168px,844px 168px,846px 168px,860px 168px,862px 168px,864px 168px,866px 168px,870px 168px,872px 168px,874px 168px,876px 168px,878px 168px,880px 168px,10px 170px,20px 170px,24px 170px,32px 170px,34px 170px,42px 170px,52px 170px,62px 170px,64px 170px,66px 170px,70px 170px,78px 170px,86px 170px,94px 170px,96px 170px,100px 170px,104px 170px,108px 170px,112px 170px,116px 170px,166px 170px,172px 170px,176px 170px,180px 170px,182px 170px,186px 170px,190px 170px,194px 170px,200px 170px,202px 170px,206px 170px,208px 170px,210px 170px,214px 170px,234px 170px,236px 170px,240px 170px,242px 170px,244px 170px,246px 170px,248px 170px,250px 170px,252px 170px,254px 170px,256px 170px,258px 170px,260px 170px,262px 170px,264px 170px,266px 170px,268px 170px,270px 170px,272px 170px,274px 170px,276px 170px,278px 170px,280px 170px,282px 170px,284px 170px,286px 170px,288px 170px,290px 170px,292px 170px,294px 170px,296px 170px,298px 170px,300px 170px,302px 170px,304px 170px,306px 170px,308px 170px,316px 170px,318px 170px,320px 170px,322px 170px,324px 170px,326px 170px,328px 170px,330px 170px,334px 170px,336px 170px,340px 170px,358px 170px,360px 170px,384px 170px,386px 170px,390px 170px,392px 170px,396px 170px,398px 170px,404px 170px,410px 170px,424px 170px,430px 170px,440px 170px,446px 170px,448px 170px,450px 170px,452px 170px,520px 170px,522px 170px,524px 170px,526px 170px,528px 170px,530px 170px,532px 170px,536px 170px,544px 170px,598px 170px,600px 170px,602px 170px,604px 170px,606px 170px,608px 170px,610px 170px,612px 170px,614px 170px,616px 170px,618px 170px,620px 170px,622px 170px,624px 170px,644px 170px,646px 170px,654px 170px,662px 170px,706px 170px,708px 170px,710px 170px,712px 170px,714px 170px,716px 170px,718px 170px,720px 170px,722px 170px,724px 170px,726px 170px,728px 170px,730px 170px,732px 170px,736px 170px,738px 170px,740px 170px,742px 170px,744px 170px,746px 170px,748px 170px,750px 170px,786px 170px,790px 170px,800px 170px,802px 170px,804px 170px,806px 170px,808px 170px,810px 170px,874px 170px,880px 170px,10px 172px,14px 172px,16px 172px,20px 172px,24px 172px,26px 172px,28px 172px,30px 172px,32px 172px,34px 172px,36px 172px,38px 172px,42px 172px,52px 172px,62px 172px,70px 172px,78px 172px,86px 172px,94px 172px,96px 172px,100px 172px,104px 172px,108px 172px,112px 172px,116px 172px,142px 172px,144px 172px,166px 172px,172px 172px,180px 172px,182px 172px,190px 172px,194px 172px,200px 172px,202px 172px,206px 172px,210px 172px,214px 172px,220px 172px,222px 172px,224px 172px,226px 172px,228px 172px,234px 172px,236px 172px,238px 172px,314px 172px,316px 172px,318px 172px,320px 172px,322px 172px,324px 172px,326px 172px,328px 172px,330px 172px,334px 172px,336px 172px,340px 172px,358px 172px,360px 172px,366px 172px,370px 172px,378px 172px,384px 172px,386px 172px,390px 172px,392px 172px,396px 172px,398px 172px,440px 172px,446px 172px,448px 172px,450px 172px,468px 172px,470px 172px,478px 172px,480px 172px,482px 172px,484px 172px,486px 172px,488px 172px,490px 172px,492px 172px,494px 172px,496px 172px,500px 172px,502px 172px,504px 172px,506px 172px,508px 172px,520px 172px,522px 172px,524px 172px,526px 172px,528px 172px,530px 172px,532px 172px,534px 172px,536px 172px,538px 172px,540px 172px,544px 172px,554px 172px,586px 172px,598px 172px,600px 172px,602px 172px,604px 172px,606px 172px,608px 172px,610px 172px,612px 172px,614px 172px,616px 172px,618px 172px,620px 172px,622px 172px,624px 172px,626px 172px,642px 172px,654px 172px,690px 172px,696px 172px,698px 172px,706px 172px,710px 172px,714px 172px,718px 172px,720px 172px,722px 172px,724px 172px,730px 172px,732px 172px,736px 172px,738px 172px,740px 172px,742px 172px,744px 172px,748px 172px,750px 172px,786px 172px,790px 172px,802px 172px,804px 172px,818px 172px,820px 172px,822px 172px,824px 172px,826px 172px,828px 172px,830px 172px,832px 172px,834px 172px,10px 174px,24px 174px,32px 174px,34px 174px,36px 174px,38px 174px,40px 174px,42px 174px,44px 174px,46px 174px,48px 174px,50px 174px,52px 174px,60px 174px,62px 174px,70px 174px,78px 174px,86px 174px,94px 174px,96px 174px,100px 174px,104px 174px,108px 174px,112px 174px,116px 174px,166px 174px,172px 174px,180px 174px,190px 174px,194px 174px,200px 174px,202px 174px,204px 174px,206px 174px,208px 174px,210px 174px,212px 174px,214px 174px,218px 174px,220px 174px,222px 174px,224px 174px,226px 174px,228px 174px,234px 174px,240px 174px,322px 174px,324px 174px,328px 174px,330px 174px,334px 174px,336px 174px,340px 174px,352px 174px,358px 174px,360px 174px,384px 174px,386px 174px,390px 174px,392px 174px,396px 174px,398px 174px,446px 174px,448px 174px,450px 174px,454px 174px,456px 174px,458px 174px,460px 174px,462px 174px,520px 174px,522px 174px,524px 174px,526px 174px,530px 174px,532px 174px,534px 174px,538px 174px,544px 174px,548px 174px,586px 174px,594px 174px,598px 174px,600px 174px,602px 174px,604px 174px,606px 174px,608px 174px,610px 174px,612px 174px,614px 174px,616px 174px,618px 174px,620px 174px,622px 174px,624px 174px,626px 174px,646px 174px,654px 174px,706px 174px,710px 174px,712px 174px,714px 174px,716px 174px,718px 174px,720px 174px,722px 174px,724px 174px,726px 174px,728px 174px,730px 174px,732px 174px,738px 174px,740px 174px,742px 174px,744px 174px,746px 174px,748px 174px,750px 174px,780px 174px,786px 174px,790px 174px,808px 174px,810px 174px,812px 174px,816px 174px,818px 174px,820px 174px,822px 174px,824px 174px,826px 174px,828px 174px,830px 174px,832px 174px,834px 174px,836px 174px,838px 174px,840px 174px,842px 174px,844px 174px,846px 174px,848px 174px,850px 174px,852px 174px,854px 174px,856px 174px,858px 174px,860px 174px,862px 174px,864px 174px,866px 174px,868px 174px,870px 174px,872px 174px,874px 174px,876px 174px,878px 174px,880px 174px,10px 176px,14px 176px,20px 176px,24px 176px,28px 176px,32px 176px,34px 176px,42px 176px,44px 176px,52px 176px,60px 176px,62px 176px,70px 176px,78px 176px,86px 176px,94px 176px,96px 176px,100px 176px,104px 176px,108px 176px,112px 176px,116px 176px,138px 176px,140px 176px,146px 176px,148px 176px,150px 176px,152px 176px,158px 176px,160px 176px,166px 176px,172px 176px,180px 176px,190px 176px,194px 176px,200px 176px,202px 176px,204px 176px,206px 176px,208px 176px,210px 176px,212px 176px,214px 176px,328px 176px,330px 176px,334px 176px,336px 176px,340px 176px,358px 176px,360px 176px,384px 176px,386px 176px,390px 176px,392px 176px,396px 176px,398px 176px,404px 176px,406px 176px,410px 176px,416px 176px,418px 176px,424px 176px,430px 176px,446px 176px,448px 176px,468px 176px,470px 176px,472px 176px,476px 176px,478px 176px,480px 176px,482px 176px,484px 176px,488px 176px,490px 176px,492px 176px,494px 176px,496px 176px,500px 176px,502px 176px,504px 176px,506px 176px,508px 176px,520px 176px,536px 176px,544px 176px,554px 176px,562px 176px,564px 176px,578px 176px,598px 176px,600px 176px,602px 176px,604px 176px,606px 176px,608px 176px,610px 176px,612px 176px,614px 176px,616px 176px,618px 176px,620px 176px,622px 176px,624px 176px,626px 176px,632px 176px,642px 176px,654px 176px,662px 176px,664px 176px,666px 176px,668px 176px,670px 176px,676px 176px,678px 176px,680px 176px,682px 176px,684px 176px,686px 176px,690px 176px,692px 176px,694px 176px,696px 176px,698px 176px,700px 176px,706px 176px,708px 176px,710px 176px,712px 176px,714px 176px,716px 176px,718px 176px,720px 176px,722px 176px,724px 176px,726px 176px,730px 176px,732px 176px,736px 176px,738px 176px,740px 176px,742px 176px,744px 176px,746px 176px,748px 176px,750px 176px,758px 176px,766px 176px,786px 176px,790px 176px,802px 176px,808px 176px,810px 176px,812px 176px,832px 176px,834px 176px,836px 176px,838px 176px,840px 176px,842px 176px,844px 176px,846px 176px,848px 176px,850px 176px,852px 176px,854px 176px,856px 176px,858px 176px,860px 176px,862px 176px,864px 176px,866px 176px,868px 176px,870px 176px,872px 176px,874px 176px,876px 176px,878px 176px,880px 176px,10px 178px,14px 178px,24px 178px,32px 178px,34px 178px,38px 178px,42px 178px,52px 178px,56px 178px,60px 178px,62px 178px,70px 178px,78px 178px,82px 178px,86px 178px,90px 178px,94px 178px,96px 178px,100px 178px,104px 178px,108px 178px,112px 178px,116px 178px,166px 178px,172px 178px,180px 178px,190px 178px,194px 178px,200px 178px,202px 178px,206px 178px,210px 178px,214px 178px,218px 178px,224px 178px,226px 178px,228px 178px,230px 178px,232px 178px,234px 178px,236px 178px,240px 178px,242px 178px,248px 178px,252px 178px,254px 178px,256px 178px,258px 178px,260px 178px,262px 178px,264px 178px,266px 178px,268px 178px,270px 178px,272px 178px,274px 178px,276px 178px,278px 178px,280px 178px,282px 178px,284px 178px,286px 178px,292px 178px,310px 178px,316px 178px,318px 178px,320px 178px,322px 178px,324px 178px,326px 178px,340px 178px,358px 178px,360px 178px,366px 178px,370px 178px,374px 178px,378px 178px,384px 178px,386px 178px,390px 178px,392px 178px,396px 178px,398px 178px,446px 178px,450px 178px,460px 178px,462px 178px,466px 178px,468px 178px,506px 178px,520px 178px,522px 178px,524px 178px,526px 178px,528px 178px,530px 178px,532px 178px,534px 178px,536px 178px,538px 178px,540px 178px,544px 178px,554px 178px,562px 178px,570px 178px,586px 178px,594px 178px,598px 178px,600px 178px,602px 178px,604px 178px,606px 178px,608px 178px,610px 178px,612px 178px,616px 178px,618px 178px,620px 178px,622px 178px,624px 178px,626px 178px,642px 178px,650px 178px,706px 178px,708px 178px,710px 178px,712px 178px,716px 178px,720px 178px,724px 178px,726px 178px,728px 178px,730px 178px,732px 178px,736px 178px,738px 178px,740px 178px,742px 178px,744px 178px,746px 178px,748px 178px,750px 178px,784px 178px,786px 178px,790px 178px,10px 180px,24px 180px,26px 180px,32px 180px,34px 180px,42px 180px,52px 180px,60px 180px,70px 180px,78px 180px,82px 180px,86px 180px,90px 180px,94px 180px,96px 180px,100px 180px,104px 180px,108px 180px,112px 180px,116px 180px,166px 180px,172px 180px,180px 180px,190px 180px,194px 180px,200px 180px,202px 180px,206px 180px,210px 180px,214px 180px,318px 180px,320px 180px,322px 180px,324px 180px,326px 180px,328px 180px,330px 180px,332px 180px,358px 180px,360px 180px,370px 180px,374px 180px,378px 180px,384px 180px,386px 180px,390px 180px,392px 180px,396px 180px,398px 180px,440px 180px,446px 180px,448px 180px,454px 180px,478px 180px,480px 180px,482px 180px,484px 180px,490px 180px,492px 180px,494px 180px,496px 180px,520px 180px,522px 180px,524px 180px,526px 180px,528px 180px,530px 180px,532px 180px,534px 180px,536px 180px,538px 180px,540px 180px,544px 180px,548px 180px,578px 180px,598px 180px,600px 180px,602px 180px,604px 180px,606px 180px,608px 180px,610px 180px,612px 180px,614px 180px,616px 180px,618px 180px,620px 180px,622px 180px,624px 180px,626px 180px,662px 180px,664px 180px,668px 180px,670px 180px,674px 180px,676px 180px,682px 180px,684px 180px,688px 180px,690px 180px,692px 180px,696px 180px,698px 180px,706px 180px,708px 180px,710px 180px,712px 180px,714px 180px,716px 180px,718px 180px,720px 180px,722px 180px,724px 180px,726px 180px,728px 180px,730px 180px,732px 180px,736px 180px,738px 180px,740px 180px,742px 180px,744px 180px,746px 180px,748px 180px,750px 180px,786px 180px,788px 180px,790px 180px,808px 180px,810px 180px,812px 180px,814px 180px,816px 180px,818px 180px,820px 180px,844px 180px,846px 180px,848px 180px,850px 180px,854px 180px,856px 180px,858px 180px,864px 180px,866px 180px,868px 180px,870px 180px,872px 180px,874px 180px,878px 180px,880px 180px,4px 182px,6px 182px,8px 182px,10px 182px,18px 182px,24px 182px,26px 182px,30px 182px,32px 182px,34px 182px,36px 182px,38px 182px,40px 182px,42px 182px,44px 182px,50px 182px,52px 182px,60px 182px,70px 182px,78px 182px,86px 182px,94px 182px,96px 182px,100px 182px,104px 182px,108px 182px,112px 182px,116px 182px,136px 182px,142px 182px,144px 182px,146px 182px,148px 182px,154px 182px,156px 182px,158px 182px,160px 182px,166px 182px,172px 182px,176px 182px,180px 182px,182px 182px,186px 182px,190px 182px,194px 182px,200px 182px,202px 182px,204px 182px,206px 182px,208px 182px,210px 182px,212px 182px,214px 182px,316px 182px,334px 182px,336px 182px,338px 182px,340px 182px,342px 182px,358px 182px,360px 182px,384px 182px,386px 182px,390px 182px,392px 182px,396px 182px,398px 182px,404px 182px,410px 182px,416px 182px,418px 182px,424px 182px,430px 182px,446px 182px,448px 182px,450px 182px,462px 182px,466px 182px,468px 182px,470px 182px,472px 182px,478px 182px,480px 182px,482px 182px,484px 182px,490px 182px,492px 182px,494px 182px,496px 182px,520px 182px,526px 182px,544px 182px,598px 182px,602px 182px,604px 182px,606px 182px,608px 182px,610px 182px,612px 182px,614px 182px,616px 182px,618px 182px,620px 182px,622px 182px,624px 182px,626px 182px,642px 182px,706px 182px,710px 182px,712px 182px,714px 182px,716px 182px,718px 182px,720px 182px,722px 182px,724px 182px,726px 182px,728px 182px,730px 182px,732px 182px,736px 182px,738px 182px,740px 182px,742px 182px,744px 182px,746px 182px,748px 182px,750px 182px,756px 182px,758px 182px,760px 182px,766px 182px,768px 182px,774px 182px,776px 182px,778px 182px,780px 182px,786px 182px,790px 182px,802px 182px,804px 182px,806px 182px,808px 182px,810px 182px,812px 182px,866px 182px,868px 182px,870px 182px,872px 182px,874px 182px,878px 182px,880px 182px,10px 184px,24px 184px,32px 184px,34px 184px,42px 184px,44px 184px,48px 184px,50px 184px,52px 184px,56px 184px,60px 184px,70px 184px,78px 184px,86px 184px,94px 184px,96px 184px,100px 184px,104px 184px,108px 184px,112px 184px,116px 184px,166px 184px,172px 184px,180px 184px,182px 184px,186px 184px,190px 184px,194px 184px,200px 184px,202px 184px,204px 184px,206px 184px,208px 184px,210px 184px,212px 184px,214px 184px,220px 184px,326px 184px,328px 184px,330px 184px,332px 184px,342px 184px,344px 184px,346px 184px,358px 184px,360px 184px,384px 184px,386px 184px,390px 184px,392px 184px,396px 184px,398px 184px,440px 184px,446px 184px,448px 184px,450px 184px,454px 184px,456px 184px,460px 184px,524px 184px,530px 184px,532px 184px,544px 184px,598px 184px,600px 184px,602px 184px,604px 184px,606px 184px,608px 184px,610px 184px,612px 184px,614px 184px,616px 184px,618px 184px,620px 184px,622px 184px,624px 184px,626px 184px,706px 184px,708px 184px,710px 184px,712px 184px,714px 184px,716px 184px,718px 184px,720px 184px,722px 184px,724px 184px,726px 184px,728px 184px,730px 184px,732px 184px,736px 184px,738px 184px,740px 184px,742px 184px,744px 184px,746px 184px,748px 184px,750px 184px,786px 184px,790px 184px,802px 184px,818px 184px,822px 184px,824px 184px,826px 184px,828px 184px,830px 184px,4px 186px,10px 186px,24px 186px,28px 186px,32px 186px,34px 186px,38px 186px,42px 186px,52px 186px,60px 186px,70px 186px,78px 186px,86px 186px,94px 186px,96px 186px,100px 186px,104px 186px,108px 186px,112px 186px,136px 186px,138px 186px,140px 186px,142px 186px,148px 186px,150px 186px,154px 186px,156px 186px,158px 186px,160px 186px,162px 186px,166px 186px,172px 186px,180px 186px,182px 186px,190px 186px,194px 186px,200px 186px,202px 186px,206px 186px,210px 186px,214px 186px,220px 186px,226px 186px,228px 186px,230px 186px,232px 186px,234px 186px,236px 186px,238px 186px,240px 186px,242px 186px,244px 186px,246px 186px,248px 186px,250px 186px,252px 186px,254px 186px,256px 186px,258px 186px,260px 186px,262px 186px,266px 186px,268px 186px,270px 186px,272px 186px,274px 186px,276px 186px,278px 186px,280px 186px,282px 186px,290px 186px,292px 186px,294px 186px,296px 186px,298px 186px,304px 186px,306px 186px,308px 186px,310px 186px,314px 186px,316px 186px,318px 186px,320px 186px,322px 186px,324px 186px,336px 186px,338px 186px,352px 186px,358px 186px,360px 186px,366px 186px,370px 186px,374px 186px,378px 186px,384px 186px,386px 186px,390px 186px,392px 186px,396px 186px,398px 186px,404px 186px,410px 186px,416px 186px,418px 186px,424px 186px,430px 186px,446px 186px,450px 186px,466px 186px,468px 186px,470px 186px,472px 186px,478px 186px,480px 186px,482px 186px,484px 186px,488px 186px,490px 186px,492px 186px,494px 186px,496px 186px,500px 186px,502px 186px,504px 186px,506px 186px,520px 186px,526px 186px,536px 186px,544px 186px,562px 186px,578px 186px,598px 186px,600px 186px,602px 186px,604px 186px,606px 186px,608px 186px,610px 186px,612px 186px,614px 186px,616px 186px,618px 186px,620px 186px,622px 186px,624px 186px,626px 186px,632px 186px,642px 186px,656px 186px,662px 186px,664px 186px,668px 186px,670px 186px,676px 186px,678px 186px,680px 186px,682px 186px,684px 186px,690px 186px,692px 186px,694px 186px,696px 186px,698px 186px,700px 186px,706px 186px,708px 186px,710px 186px,714px 186px,716px 186px,718px 186px,720px 186px,722px 186px,724px 186px,726px 186px,728px 186px,730px 186px,732px 186px,736px 186px,738px 186px,740px 186px,742px 186px,786px 186px,790px 186px,806px 186px,808px 186px,810px 186px,812px 186px,814px 186px,818px 186px,820px 186px,822px 186px,824px 186px,826px 186px,828px 186px,830px 186px,832px 186px,834px 186px,836px 186px,838px 186px,840px 186px,842px 186px,844px 186px,846px 186px,848px 186px,850px 186px,852px 186px,854px 186px,856px 186px,858px 186px,860px 186px,862px 186px,864px 186px,866px 186px,868px 186px,870px 186px,872px 186px,874px 186px,876px 186px,878px 186px,880px 186px,10px 188px,24px 188px,32px 188px,34px 188px,42px 188px,52px 188px,60px 188px,70px 188px,78px 188px,86px 188px,94px 188px,96px 188px,100px 188px,104px 188px,108px 188px,112px 188px,166px 188px,172px 188px,180px 188px,190px 188px,194px 188px,200px 188px,202px 188px,206px 188px,210px 188px,214px 188px,218px 188px,220px 188px,226px 188px,240px 188px,242px 188px,256px 188px,278px 188px,294px 188px,296px 188px,308px 188px,310px 188px,314px 188px,316px 188px,322px 188px,324px 188px,326px 188px,328px 188px,330px 188px,332px 188px,346px 188px,358px 188px,360px 188px,384px 188px,386px 188px,390px 188px,392px 188px,396px 188px,398px 188px,440px 188px,446px 188px,448px 188px,450px 188px,520px 188px,522px 188px,524px 188px,526px 188px,528px 188px,530px 188px,532px 188px,534px 188px,536px 188px,538px 188px,540px 188px,544px 188px,548px 188px,578px 188px,586px 188px,598px 188px,600px 188px,602px 188px,604px 188px,606px 188px,608px 188px,610px 188px,612px 188px,614px 188px,616px 188px,618px 188px,620px 188px,622px 188px,624px 188px,626px 188px,642px 188px,656px 188px,706px 188px,708px 188px,710px 188px,712px 188px,714px 188px,716px 188px,718px 188px,720px 188px,722px 188px,724px 188px,726px 188px,728px 188px,730px 188px,732px 188px,790px 188px,802px 188px,804px 188px,806px 188px,808px 188px,810px 188px,812px 188px,818px 188px,826px 188px,830px 188px,832px 188px,834px 188px,836px 188px,838px 188px,840px 188px,842px 188px,844px 188px,846px 188px,848px 188px,850px 188px,852px 188px,854px 188px,856px 188px,858px 188px,860px 188px,862px 188px,864px 188px,866px 188px,868px 188px,870px 188px,872px 188px,874px 188px,876px 188px,878px 188px,880px 188px,10px 190px,18px 190px,24px 190px,26px 190px,28px 190px,30px 190px,32px 190px,34px 190px,36px 190px,40px 190px,42px 190px,44px 190px,52px 190px,60px 190px,64px 190px,66px 190px,72px 190px,74px 190px,78px 190px,86px 190px,90px 190px,94px 190px,96px 190px,100px 190px,104px 190px,108px 190px,112px 190px,166px 190px,172px 190px,180px 190px,190px 190px,194px 190px,200px 190px,202px 190px,204px 190px,206px 190px,208px 190px,210px 190px,212px 190px,214px 190px,220px 190px,226px 190px,228px 190px,234px 190px,240px 190px,242px 190px,248px 190px,256px 190px,278px 190px,280px 190px,288px 190px,294px 190px,296px 190px,302px 190px,308px 190px,310px 190px,314px 190px,316px 190px,324px 190px,330px 190px,332px 190px,336px 190px,338px 190px,340px 190px,342px 190px,358px 190px,360px 190px,384px 190px,386px 190px,390px 190px,392px 190px,396px 190px,398px 190px,450px 190px,466px 190px,470px 190px,472px 190px,478px 190px,480px 190px,482px 190px,484px 190px,488px 190px,490px 190px,492px 190px,494px 190px,496px 190px,512px 190px,520px 190px,522px 190px,524px 190px,526px 190px,528px 190px,530px 190px,532px 190px,534px 190px,536px 190px,538px 190px,540px 190px,544px 190px,554px 190px,556px 190px,562px 190px,564px 190px,570px 190px,598px 190px,600px 190px,602px 190px,604px 190px,606px 190px,608px 190px,610px 190px,612px 190px,614px 190px,616px 190px,618px 190px,620px 190px,622px 190px,624px 190px,626px 190px,642px 190px,656px 190px,662px 190px,664px 190px,666px 190px,668px 190px,670px 190px,672px 190px,674px 190px,676px 190px,678px 190px,680px 190px,682px 190px,684px 190px,692px 190px,694px 190px,706px 190px,708px 190px,710px 190px,712px 190px,714px 190px,716px 190px,718px 190px,720px 190px,722px 190px,724px 190px,726px 190px,728px 190px,740px 190px,742px 190px,748px 190px,750px 190px,752px 190px,754px 190px,756px 190px,758px 190px,760px 190px,762px 190px,764px 190px,766px 190px,768px 190px,770px 190px,772px 190px,774px 190px,776px 190px,778px 190px,780px 190px,782px 190px,786px 190px,790px 190px,802px 190px,10px 192px,18px 192px,24px 192px,32px 192px,34px 192px,36px 192px,38px 192px,40px 192px,42px 192px,44px 192px,46px 192px,48px 192px,50px 192px,52px 192px,60px 192px,70px 192px,78px 192px,86px 192px,94px 192px,96px 192px,100px 192px,104px 192px,108px 192px,112px 192px,136px 192px,142px 192px,148px 192px,150px 192px,156px 192px,158px 192px,166px 192px,172px 192px,180px 192px,190px 192px,194px 192px,200px 192px,202px 192px,204px 192px,206px 192px,208px 192px,210px 192px,212px 192px,214px 192px,220px 192px,224px 192px,226px 192px,240px 192px,256px 192px,278px 192px,294px 192px,296px 192px,308px 192px,310px 192px,314px 192px,316px 192px,324px 192px,330px 192px,332px 192px,338px 192px,340px 192px,344px 192px,346px 192px,348px 192px,358px 192px,360px 192px,366px 192px,370px 192px,374px 192px,378px 192px,384px 192px,386px 192px,390px 192px,392px 192px,396px 192px,398px 192px,404px 192px,406px 192px,410px 192px,416px 192px,418px 192px,424px 192px,430px 192px,440px 192px,450px 192px,454px 192px,456px 192px,460px 192px,462px 192px,520px 192px,526px 192px,544px 192px,598px 192px,600px 192px,602px 192px,604px 192px,606px 192px,608px 192px,610px 192px,612px 192px,614px 192px,616px 192px,618px 192px,620px 192px,622px 192px,624px 192px,626px 192px,642px 192px,656px 192px,706px 192px,708px 192px,710px 192px,712px 192px,714px 192px,716px 192px,718px 192px,720px 192px,722px 192px,724px 192px,726px 192px,732px 192px,734px 192px,736px 192px,738px 192px,740px 192px,742px 192px,744px 192px,748px 192px,754px 192px,760px 192px,764px 192px,770px 192px,790px 192px,810px 192px,812px 192px,814px 192px,822px 192px,824px 192px,826px 192px,828px 192px,830px 192px,832px 192px,834px 192px,854px 192px,856px 192px,858px 192px,860px 192px,862px 192px,864px 192px,866px 192px,868px 192px,870px 192px,24px 194px,28px 194px,32px 194px,42px 194px,52px 194px,60px 194px,70px 194px,78px 194px,86px 194px,94px 194px,96px 194px,100px 194px,104px 194px,108px 194px,112px 194px,166px 194px,172px 194px,180px 194px,182px 194px,186px 194px,188px 194px,190px 194px,194px 194px,200px 194px,202px 194px,206px 194px,210px 194px,214px 194px,218px 194px,220px 194px,224px 194px,226px 194px,228px 194px,240px 194px,242px 194px,248px 194px,256px 194px,280px 194px,294px 194px,296px 194px,308px 194px,310px 194px,314px 194px,316px 194px,324px 194px,330px 194px,332px 194px,338px 194px,346px 194px,348px 194px,352px 194px,358px 194px,360px 194px,384px 194px,386px 194px,390px 194px,392px 194px,396px 194px,398px 194px,440px 194px,468px 194px,470px 194px,472px 194px,478px 194px,480px 194px,482px 194px,484px 194px,488px 194px,490px 194px,492px 194px,494px 194px,496px 194px,500px 194px,502px 194px,504px 194px,506px 194px,508px 194px,512px 194px,526px 194px,544px 194px,548px 194px,594px 194px,598px 194px,600px 194px,602px 194px,604px 194px,606px 194px,608px 194px,610px 194px,612px 194px,614px 194px,616px 194px,618px 194px,620px 194px,622px 194px,624px 194px,626px 194px,642px 194px,648px 194px,656px 194px,706px 194px,708px 194px,710px 194px,712px 194px,714px 194px,716px 194px,718px 194px,720px 194px,722px 194px,724px 194px,726px 194px,732px 194px,734px 194px,736px 194px,738px 194px,740px 194px,804px 194px,806px 194px,808px 194px,810px 194px,812px 194px,854px 194px,856px 194px,858px 194px,860px 194px,862px 194px,864px 194px,866px 194px,868px 194px,870px 194px,4px 196px,10px 196px,24px 196px,32px 196px,42px 196px,52px 196px,60px 196px,68px 196px,70px 196px,78px 196px,86px 196px,94px 196px,96px 196px,100px 196px,104px 196px,108px 196px,136px 196px,142px 196px,144px 196px,150px 196px,156px 196px,180px 196px,182px 196px,184px 196px,186px 196px,190px 196px,194px 196px,200px 196px,202px 196px,206px 196px,208px 196px,210px 196px,214px 196px,220px 196px,226px 196px,228px 196px,240px 196px,242px 196px,256px 196px,278px 196px,294px 196px,296px 196px,308px 196px,310px 196px,314px 196px,316px 196px,324px 196px,330px 196px,332px 196px,338px 196px,342px 196px,346px 196px,348px 196px,358px 196px,360px 196px,384px 196px,386px 196px,390px 196px,392px 196px,396px 196px,398px 196px,440px 196px,450px 196px,458px 196px,460px 196px,462px 196px,520px 196px,544px 196px,554px 196px,556px 196px,562px 196px,564px 196px,570px 196px,572px 196px,578px 196px,586px 196px,598px 196px,600px 196px,602px 196px,604px 196px,606px 196px,608px 196px,610px 196px,612px 196px,614px 196px,616px 196px,618px 196px,620px 196px,622px 196px,624px 196px,626px 196px,642px 196px,656px 196px,684px 196px,686px 196px,688px 196px,690px 196px,698px 196px,706px 196px,710px 196px,712px 196px,714px 196px,716px 196px,718px 196px,720px 196px,722px 196px,724px 196px,726px 196px,732px 196px,818px 196px,10px 198px,24px 198px,26px 198px,32px 198px,34px 198px,42px 198px,52px 198px,60px 198px,68px 198px,78px 198px,86px 198px,94px 198px,96px 198px,190px 198px,194px 198px,200px 198px,202px 198px,204px 198px,206px 198px,208px 198px,210px 198px,212px 198px,214px 198px,218px 198px,220px 198px,224px 198px,226px 198px,228px 198px,234px 198px,240px 198px,242px 198px,248px 198px,254px 198px,256px 198px,264px 198px,270px 198px,278px 198px,280px 198px,294px 198px,296px 198px,308px 198px,310px 198px,314px 198px,316px 198px,324px 198px,330px 198px,332px 198px,338px 198px,346px 198px,348px 198px,352px 198px,358px 198px,360px 198px,364px 198px,370px 198px,374px 198px,378px 198px,384px 198px,386px 198px,390px 198px,392px 198px,396px 198px,398px 198px,440px 198px,446px 198px,470px 198px,472px 198px,478px 198px,480px 198px,482px 198px,484px 198px,490px 198px,492px 198px,494px 198px,496px 198px,502px 198px,504px 198px,506px 198px,512px 198px,520px 198px,526px 198px,528px 198px,530px 198px,532px 198px,534px 198px,536px 198px,538px 198px,540px 198px,544px 198px,594px 198px,598px 198px,600px 198px,602px 198px,604px 198px,606px 198px,608px 198px,610px 198px,612px 198px,614px 198px,616px 198px,618px 198px,620px 198px,622px 198px,624px 198px,626px 198px,642px 198px,656px 198px,706px 198px,708px 198px,710px 198px,712px 198px,714px 198px,716px 198px,718px 198px,720px 198px,722px 198px,724px 198px,726px 198px,740px 198px,744px 198px,746px 198px,752px 198px,754px 198px,760px 198px,762px 198px,768px 198px,776px 198px,784px 198px,792px 198px,804px 198px,818px 198px,820px 198px,822px 198px,824px 198px,826px 198px,828px 198px,830px 198px,832px 198px,834px 198px,836px 198px,838px 198px,840px 198px,842px 198px,844px 198px,846px 198px,848px 198px,850px 198px,852px 198px,854px 198px,856px 198px,858px 198px,860px 198px,862px 198px,864px 198px,866px 198px,868px 198px,870px 198px,872px 198px,874px 198px,876px 198px,878px 198px,880px 198px,4px 200px,10px 200px,14px 200px,18px 200px,24px 200px,26px 200px,28px 200px,30px 200px,32px 200px,34px 200px,36px 200px,38px 200px,40px 200px,42px 200px,44px 200px,46px 200px,48px 200px,50px 200px,52px 200px,60px 200px,68px 200px,78px 200px,94px 200px,154px 200px,160px 200px,164px 200px,168px 200px,176px 200px,178px 200px,182px 200px,190px 200px,194px 200px,200px 200px,202px 200px,206px 200px,208px 200px,210px 200px,212px 200px,214px 200px,220px 200px,226px 200px,228px 200px,240px 200px,242px 200px,256px 200px,278px 200px,294px 200px,296px 200px,308px 200px,310px 200px,314px 200px,316px 200px,324px 200px,332px 200px,338px 200px,340px 200px,346px 200px,348px 200px,352px 200px,354px 200px,358px 200px,360px 200px,384px 200px,386px 200px,390px 200px,392px 200px,396px 200px,398px 200px,454px 200px,456px 200px,458px 200px,460px 200px,462px 200px,466px 200px,468px 200px,502px 200px,504px 200px,506px 200px,520px 200px,522px 200px,524px 200px,526px 200px,594px 200px,602px 200px,604px 200px,606px 200px,608px 200px,610px 200px,612px 200px,614px 200px,616px 200px,618px 200px,620px 200px,622px 200px,624px 200px,626px 200px,642px 200px,650px 200px,656px 200px,662px 200px,664px 200px,668px 200px,670px 200px,672px 200px,676px 200px,690px 200px,692px 200px,694px 200px,696px 200px,698px 200px,700px 200px,706px 200px,708px 200px,710px 200px,712px 200px,714px 200px,716px 200px,718px 200px,720px 200px,722px 200px,724px 200px,732px 200px,736px 200px,740px 200px,744px 200px,746px 200px,752px 200px,754px 200px,760px 200px,762px 200px,768px 200px,776px 200px,784px 200px,792px 200px,798px 200px,800px 200px,804px 200px,818px 200px,820px 200px,822px 200px,824px 200px,826px 200px,828px 200px,830px 200px,832px 200px,834px 200px,836px 200px,838px 200px,840px 200px,842px 200px,844px 200px,846px 200px,848px 200px,850px 200px,852px 200px,854px 200px,856px 200px,858px 200px,860px 200px,862px 200px,864px 200px,866px 200px,868px 200px,870px 200px,872px 200px,874px 200px,876px 200px,878px 200px,880px 200px,10px 202px,24px 202px,32px 202px,42px 202px,52px 202px,60px 202px,68px 202px,78px 202px,126px 202px,128px 202px,130px 202px,140px 202px,176px 202px,178px 202px,180px 202px,182px 202px,184px 202px,194px 202px,200px 202px,202px 202px,206px 202px,210px 202px,214px 202px,226px 202px,228px 202px,234px 202px,240px 202px,248px 202px,256px 202px,258px 202px,264px 202px,278px 202px,280px 202px,288px 202px,294px 202px,296px 202px,302px 202px,308px 202px,310px 202px,314px 202px,316px 202px,324px 202px,330px 202px,332px 202px,338px 202px,340px 202px,346px 202px,348px 202px,352px 202px,358px 202px,360px 202px,384px 202px,386px 202px,390px 202px,392px 202px,396px 202px,398px 202px,404px 202px,406px 202px,410px 202px,412px 202px,416px 202px,418px 202px,424px 202px,430px 202px,440px 202px,450px 202px,478px 202px,484px 202px,512px 202px,520px 202px,522px 202px,524px 202px,526px 202px,542px 202px,546px 202px,548px 202px,550px 202px,552px 202px,554px 202px,556px 202px,558px 202px,560px 202px,562px 202px,564px 202px,566px 202px,568px 202px,570px 202px,572px 202px,574px 202px,576px 202px,578px 202px,580px 202px,582px 202px,584px 202px,586px 202px,588px 202px,590px 202px,596px 202px,604px 202px,606px 202px,608px 202px,610px 202px,612px 202px,614px 202px,616px 202px,618px 202px,620px 202px,622px 202px,624px 202px,626px 202px,642px 202px,656px 202px,706px 202px,708px 202px,710px 202px,712px 202px,714px 202px,716px 202px,718px 202px,720px 202px,722px 202px,724px 202px,730px 202px,732px 202px,736px 202px,740px 202px,744px 202px,746px 202px,752px 202px,754px 202px,760px 202px,762px 202px,768px 202px,776px 202px,784px 202px,792px 202px,798px 202px,800px 202px,10px 204px,24px 204px,32px 204px,42px 204px,52px 204px,60px 204px,68px 204px,72px 204px,74px 204px,78px 204px,82px 204px,98px 204px,104px 204px,108px 204px,118px 204px,120px 204px,122px 204px,126px 204px,128px 204px,130px 204px,134px 204px,136px 204px,168px 204px,170px 204px,176px 204px,178px 204px,180px 204px,182px 204px,184px 204px,186px 204px,188px 204px,194px 204px,200px 204px,202px 204px,204px 204px,206px 204px,208px 204px,210px 204px,212px 204px,214px 204px,218px 204px,220px 204px,224px 204px,226px 204px,228px 204px,234px 204px,240px 204px,242px 204px,248px 204px,250px 204px,256px 204px,270px 204px,278px 204px,288px 204px,294px 204px,296px 204px,302px 204px,308px 204px,310px 204px,314px 204px,316px 204px,324px 204px,330px 204px,332px 204px,338px 204px,342px 204px,346px 204px,348px 204px,358px 204px,360px 204px,366px 204px,370px 204px,374px 204px,378px 204px,384px 204px,386px 204px,390px 204px,392px 204px,396px 204px,398px 204px,440px 204px,446px 204px,450px 204px,460px 204px,462px 204px,470px 204px,472px 204px,478px 204px,480px 204px,482px 204px,484px 204px,490px 204px,492px 204px,494px 204px,496px 204px,500px 204px,502px 204px,504px 204px,506px 204px,520px 204px,522px 204px,600px 204px,606px 204px,608px 204px,610px 204px,612px 204px,614px 204px,616px 204px,618px 204px,620px 204px,622px 204px,624px 204px,626px 204px,642px 204px,656px 204px,662px 204px,664px 204px,666px 204px,670px 204px,672px 204px,674px 204px,676px 204px,678px 204px,684px 204px,686px 204px,688px 204px,690px 204px,692px 204px,698px 204px,700px 204px,706px 204px,708px 204px,710px 204px,712px 204px,714px 204px,716px 204px,718px 204px,720px 204px,722px 204px,724px 204px,730px 204px,732px 204px,736px 204px,740px 204px,744px 204px,746px 204px,752px 204px,754px 204px,760px 204px,762px 204px,768px 204px,776px 204px,784px 204px,792px 204px,798px 204px,800px 204px,804px 204px,806px 204px,808px 204px,810px 204px,812px 204px,814px 204px,818px 204px,820px 204px,828px 204px,830px 204px,836px 204px,838px 204px,840px 204px,842px 204px,844px 204px,846px 204px,848px 204px,864px 204px,866px 204px,868px 204px,870px 204px,872px 204px,874px 204px,876px 204px,878px 204px,880px 204px,24px 206px,32px 206px,42px 206px,52px 206px,60px 206px,68px 206px,72px 206px,74px 206px,78px 206px,82px 206px,98px 206px,120px 206px,126px 206px,128px 206px,130px 206px,134px 206px,136px 206px,140px 206px,142px 206px,144px 206px,146px 206px,150px 206px,156px 206px,158px 206px,160px 206px,168px 206px,170px 206px,176px 206px,184px 206px,186px 206px,188px 206px,190px 206px,194px 206px,200px 206px,202px 206px,204px 206px,206px 206px,208px 206px,210px 206px,212px 206px,214px 206px,220px 206px,224px 206px,226px 206px,228px 206px,234px 206px,240px 206px,256px 206px,258px 206px,264px 206px,270px 206px,278px 206px,280px 206px,288px 206px,294px 206px,296px 206px,302px 206px,308px 206px,310px 206px,314px 206px,316px 206px,324px 206px,330px 206px,332px 206px,338px 206px,342px 206px,346px 206px,348px 206px,358px 206px,360px 206px,384px 206px,386px 206px,390px 206px,392px 206px,396px 206px,398px 206px,440px 206px,520px 206px,522px 206px,604px 206px,606px 206px,608px 206px,610px 206px,612px 206px,620px 206px,624px 206px,626px 206px,642px 206px,656px 206px,706px 206px,708px 206px,710px 206px,712px 206px,714px 206px,716px 206px,718px 206px,720px 206px,722px 206px,724px 206px,730px 206px,732px 206px,736px 206px,740px 206px,744px 206px,746px 206px,752px 206px,760px 206px,762px 206px,768px 206px,776px 206px,784px 206px,792px 206px,798px 206px,800px 206px,804px 206px,806px 206px,808px 206px,810px 206px,812px 206px,830px 206px,838px 206px,840px 206px,842px 206px,844px 206px,846px 206px,848px 206px,864px 206px,866px 206px,868px 206px,870px 206px,872px 206px,874px 206px,876px 206px,878px 206px,880px 206px,8px 208px,10px 208px,14px 208px,18px 208px,24px 208px,26px 208px,28px 208px,30px 208px,32px 208px,34px 208px,36px 208px,38px 208px,40px 208px,42px 208px,44px 208px,46px 208px,50px 208px,52px 208px,60px 208px,68px 208px,78px 208px,98px 208px,120px 208px,126px 208px,128px 208px,130px 208px,134px 208px,136px 208px,156px 208px,158px 208px,160px 208px,168px 208px,170px 208px,176px 208px,178px 208px,180px 208px,184px 208px,186px 208px,188px 208px,190px 208px,194px 208px,200px 208px,202px 208px,206px 208px,208px 208px,210px 208px,214px 208px,220px 208px,228px 208px,256px 208px,278px 208px,294px 208px,296px 208px,302px 208px,308px 208px,310px 208px,314px 208px,316px 208px,322px 208px,324px 208px,330px 208px,332px 208px,338px 208px,346px 208px,348px 208px,352px 208px,358px 208px,360px 208px,384px 208px,386px 208px,390px 208px,392px 208px,396px 208px,398px 208px,404px 208px,410px 208px,416px 208px,418px 208px,424px 208px,430px 208px,440px 208px,450px 208px,458px 208px,460px 208px,462px 208px,466px 208px,468px 208px,470px 208px,472px 208px,478px 208px,480px 208px,482px 208px,484px 208px,488px 208px,490px 208px,492px 208px,494px 208px,496px 208px,500px 208px,502px 208px,504px 208px,506px 208px,508px 208px,520px 208px,522px 208px,604px 208px,606px 208px,608px 208px,610px 208px,642px 208px,656px 208px,706px 208px,710px 208px,714px 208px,718px 208px,730px 208px,732px 208px,736px 208px,740px 208px,744px 208px,746px 208px,760px 208px,762px 208px,768px 208px,776px 208px,784px 208px,792px 208px,800px 208px,18px 210px,24px 210px,32px 210px,34px 210px,40px 210px,42px 210px,44px 210px,50px 210px,52px 210px,56px 210px,60px 210px,68px 210px,78px 210px,126px 210px,128px 210px,130px 210px,134px 210px,136px 210px,156px 210px,158px 210px,160px 210px,168px 210px,170px 210px,176px 210px,178px 210px,184px 210px,186px 210px,188px 210px,190px 210px,194px 210px,200px 210px,202px 210px,206px 210px,210px 210px,214px 210px,220px 210px,226px 210px,228px 210px,232px 210px,236px 210px,240px 210px,244px 210px,254px 210px,256px 210px,276px 210px,280px 210px,290px 210px,294px 210px,296px 210px,298px 210px,306px 210px,310px 210px,314px 210px,316px 210px,318px 210px,320px 210px,322px 210px,324px 210px,326px 210px,328px 210px,330px 210px,332px 210px,334px 210px,338px 210px,340px 210px,342px 210px,344px 210px,346px 210px,348px 210px,384px 210px,386px 210px,390px 210px,392px 210px,396px 210px,398px 210px,440px 210px,446px 210px,454px 210px,456px 210px,520px 210px,522px 210px,532px 210px,534px 210px,536px 210px,538px 210px,540px 210px,542px 210px,544px 210px,546px 210px,548px 210px,552px 210px,554px 210px,566px 210px,568px 210px,570px 210px,572px 210px,574px 210px,576px 210px,578px 210px,580px 210px,582px 210px,584px 210px,586px 210px,588px 210px,590px 210px,592px 210px,594px 210px,642px 210px,656px 210px,662px 210px,664px 210px,666px 210px,668px 210px,670px 210px,676px 210px,678px 210px,680px 210px,682px 210px,684px 210px,686px 210px,688px 210px,694px 210px,696px 210px,698px 210px,700px 210px,730px 210px,736px 210px,740px 210px,744px 210px,746px 210px,752px 210px,754px 210px,760px 210px,762px 210px,768px 210px,776px 210px,784px 210px,792px 210px,798px 210px,800px 210px,804px 210px,806px 210px,808px 210px,810px 210px,812px 210px,814px 210px,818px 210px,820px 210px,822px 210px,824px 210px,826px 210px,828px 210px,830px 210px,832px 210px,834px 210px,836px 210px,838px 210px,840px 210px,842px 210px,844px 210px,846px 210px,848px 210px,850px 210px,852px 210px,854px 210px,856px 210px,858px 210px,860px 210px,862px 210px,864px 210px,866px 210px,868px 210px,870px 210px,872px 210px,874px 210px,876px 210px,878px 210px,880px 210px,18px 212px,24px 212px,32px 212px,42px 212px,52px 212px,60px 212px,68px 212px,78px 212px,86px 212px,98px 212px,120px 212px,126px 212px,128px 212px,130px 212px,134px 212px,136px 212px,142px 212px,156px 212px,168px 212px,170px 212px,176px 212px,178px 212px,182px 212px,184px 212px,186px 212px,188px 212px,190px 212px,194px 212px,200px 212px,202px 212px,204px 212px,206px 212px,208px 212px,210px 212px,212px 212px,214px 212px,218px 212px,220px 212px,328px 212px,330px 212px,332px 212px,334px 212px,336px 212px,338px 212px,340px 212px,342px 212px,344px 212px,346px 212px,370px 212px,372px 212px,392px 212px,396px 212px,398px 212px,404px 212px,410px 212px,416px 212px,418px 212px,424px 212px,430px 212px,440px 212px,478px 212px,480px 212px,482px 212px,484px 212px,490px 212px,492px 212px,494px 212px,496px 212px,500px 212px,502px 212px,504px 212px,506px 212px,508px 212px,520px 212px,522px 212px,642px 212px,656px 212px,706px 212px,708px 212px,710px 212px,712px 212px,714px 212px,718px 212px,720px 212px,722px 212px,724px 212px,726px 212px,736px 212px,740px 212px,746px 212px,760px 212px,762px 212px,768px 212px,770px 212px,776px 212px,784px 212px,792px 212px,798px 212px,800px 212px,804px 212px,808px 212px,810px 212px,812px 212px,818px 212px,820px 212px,822px 212px,824px 212px,826px 212px,828px 212px,830px 212px,832px 212px,834px 212px,836px 212px,838px 212px,840px 212px,842px 212px,844px 212px,846px 212px,848px 212px,850px 212px,852px 212px,854px 212px,856px 212px,858px 212px,860px 212px,862px 212px,864px 212px,866px 212px,868px 212px,870px 212px,872px 212px,874px 212px,876px 212px,878px 212px,880px 212px,4px 214px,10px 214px,18px 214px,20px 214px,22px 214px,24px 214px,26px 214px,28px 214px,32px 214px,42px 214px,52px 214px,60px 214px,126px 214px,128px 214px,130px 214px,134px 214px,176px 214px,184px 214px,194px 214px,200px 214px,202px 214px,204px 214px,206px 214px,208px 214px,210px 214px,212px 214px,214px 214px,248px 214px,264px 214px,274px 214px,278px 214px,280px 214px,284px 214px,290px 214px,296px 214px,310px 214px,314px 214px,316px 214px,318px 214px,320px 214px,322px 214px,324px 214px,326px 214px,328px 214px,330px 214px,352px 214px,354px 214px,356px 214px,358px 214px,360px 214px,362px 214px,364px 214px,370px 214px,372px 214px,374px 214px,376px 214px,378px 214px,380px 214px,382px 214px,384px 214px,386px 214px,388px 214px,440px 214px,450px 214px,516px 214px,520px 214px,522px 214px,642px 214px,650px 214px,656px 214px,706px 214px,710px 214px,714px 214px,718px 214px,720px 214px,722px 214px,724px 214px,726px 214px,736px 214px,740px 214px,746px 214px,752px 214px,754px 214px,760px 214px,762px 214px,768px 214px,770px 214px,776px 214px,784px 214px,792px 214px,798px 214px,10px 216px,24px 216px,26px 216px,28px 216px,30px 216px,32px 216px,318px 216px,320px 216px,322px 216px,324px 216px,326px 216px,328px 216px,330px 216px,332px 216px,334px 216px,336px 216px,338px 216px,340px 216px,342px 216px,344px 216px,346px 216px,364px 216px,370px 216px,372px 216px,374px 216px,376px 216px,378px 216px,380px 216px,382px 216px,384px 216px,386px 216px,388px 216px,390px 216px,392px 216px,394px 216px,396px 216px,398px 216px,400px 216px,402px 216px,404px 216px,406px 216px,440px 216px,466px 216px,468px 216px,470px 216px,472px 216px,478px 216px,480px 216px,482px 216px,484px 216px,490px 216px,492px 216px,494px 216px,496px 216px,500px 216px,502px 216px,504px 216px,506px 216px,508px 216px,512px 216px,516px 216px,520px 216px,522px 216px,532px 216px,534px 216px,536px 216px,538px 216px,540px 216px,542px 216px,546px 216px,548px 216px,550px 216px,552px 216px,554px 216px,558px 216px,560px 216px,562px 216px,566px 216px,568px 216px,572px 216px,574px 216px,576px 216px,578px 216px,580px 216px,582px 216px,586px 216px,588px 216px,592px 216px,594px 216px,642px 216px,656px 216px,682px 216px,692px 216px,698px 216px,700px 216px,706px 216px,710px 216px,714px 216px,718px 216px,720px 216px,722px 216px,724px 216px,726px 216px,730px 216px,736px 216px,740px 216px,746px 216px,754px 216px,760px 216px,762px 216px,768px 216px,770px 216px,776px 216px,778px 216px,784px 216px,792px 216px,798px 216px,804px 216px,814px 216px,816px 216px,818px 216px,820px 216px,822px 216px,824px 216px,826px 216px,828px 216px,830px 216px,832px 216px,834px 216px,836px 216px,838px 216px,840px 216px,842px 216px,844px 216px,846px 216px,848px 216px,850px 216px,852px 216px,854px 216px,856px 216px,858px 216px,860px 216px,862px 216px,864px 216px,866px 216px,868px 216px,870px 216px,872px 216px,874px 216px,876px 216px,878px 216px,880px 216px,2px 218px,6px 218px,8px 218px,32px 218px,34px 218px,36px 218px,166px 218px,168px 218px,170px 218px,172px 218px,174px 218px,176px 218px,178px 218px,180px 218px,182px 218px,184px 218px,186px 218px,188px 218px,190px 218px,192px 218px,194px 218px,196px 218px,198px 218px,200px 218px,202px 218px,204px 218px,206px 218px,208px 218px,210px 218px,212px 218px,214px 218px,216px 218px,218px 218px,220px 218px,222px 218px,224px 218px,226px 218px,228px 218px,230px 218px,232px 218px,234px 218px,236px 218px,310px 218px,316px 218px,364px 218px,370px 218px,380px 218px,388px 218px,390px 218px,392px 218px,394px 218px,396px 218px,398px 218px,400px 218px,402px 218px,404px 218px,406px 218px,408px 218px,410px 218px,412px 218px,418px 218px,424px 218px,430px 218px,440px 218px,454px 218px,456px 218px,458px 218px,460px 218px,534px 218px,540px 218px,546px 218px,548px 218px,550px 218px,552px 218px,554px 218px,560px 218px,566px 218px,568px 218px,572px 218px,574px 218px,576px 218px,578px 218px,580px 218px,586px 218px,588px 218px,592px 218px,594px 218px,608px 218px,612px 218px,616px 218px,620px 218px,642px 218px,656px 218px,706px 218px,708px 218px,710px 218px,712px 218px,714px 218px,718px 218px,720px 218px,722px 218px,724px 218px,726px 218px,730px 218px,736px 218px,740px 218px,746px 218px,760px 218px,762px 218px,768px 218px,770px 218px,776px 218px,784px 218px,792px 218px,798px 218px,10px 220px,22px 220px,24px 220px,32px 220px,322px 220px,324px 220px,364px 220px,370px 220px,374px 220px,380px 220px,390px 220px,402px 220px,404px 220px,410px 220px,412px 220px,440px 220px,470px 220px,472px 220px,478px 220px,480px 220px,482px 220px,484px 220px,490px 220px,492px 220px,494px 220px,496px 220px,502px 220px,504px 220px,506px 220px,510px 220px,512px 220px,514px 220px,516px 220px,518px 220px,520px 220px,522px 220px,642px 220px,650px 220px,656px 220px,662px 220px,664px 220px,668px 220px,670px 220px,676px 220px,678px 220px,680px 220px,682px 220px,684px 220px,692px 220px,696px 220px,698px 220px,700px 220px,706px 220px,710px 220px,714px 220px,718px 220px,720px 220px,722px 220px,724px 220px,726px 220px,730px 220px,736px 220px,740px 220px,746px 220px,752px 220px,754px 220px,760px 220px,762px 220px,768px 220px,770px 220px,776px 220px,784px 220px,792px 220px,798px 220px,8px 222px,10px 222px,24px 222px,32px 222px,202px 222px,204px 222px,206px 222px,210px 222px,212px 222px,214px 222px,216px 222px,218px 222px,220px 222px,222px 222px,224px 222px,226px 222px,228px 222px,230px 222px,232px 222px,254px 222px,274px 222px,286px 222px,288px 222px,290px 222px,292px 222px,296px 222px,298px 222px,300px 222px,302px 222px,304px 222px,306px 222px,308px 222px,310px 222px,314px 222px,316px 222px,318px 222px,320px 222px,322px 222px,324px 222px,326px 222px,328px 222px,330px 222px,332px 222px,334px 222px,336px 222px,342px 222px,364px 222px,370px 222px,374px 222px,380px 222px,384px 222px,388px 222px,390px 222px,394px 222px,398px 222px,402px 222px,412px 222px,440px 222px,450px 222px,454px 222px,456px 222px,458px 222px,460px 222px,462px 222px,470px 222px,472px 222px,478px 222px,480px 222px,482px 222px,484px 222px,490px 222px,492px 222px,494px 222px,496px 222px,502px 222px,504px 222px,510px 222px,522px 222px,534px 222px,540px 222px,542px 222px,554px 222px,560px 222px,566px 222px,568px 222px,572px 222px,574px 222px,586px 222px,588px 222px,592px 222px,594px 222px,608px 222px,612px 222px,616px 222px,620px 222px,642px 222px,656px 222px,706px 222px,708px 222px,710px 222px,712px 222px,714px 222px,718px 222px,720px 222px,722px 222px,724px 222px,726px 222px,730px 222px,736px 222px,740px 222px,746px 222px,754px 222px,760px 222px,762px 222px,768px 222px,770px 222px,776px 222px,784px 222px,798px 222px,812px 222px,814px 222px,816px 222px,818px 222px,844px 222px,846px 222px,848px 222px,850px 222px,852px 222px,862px 222px,864px 222px,866px 222px,874px 222px,2px 224px,4px 224px,6px 224px,8px 224px,10px 224px,12px 224px,14px 224px,16px 224px,18px 224px,20px 224px,22px 224px,26px 224px,28px 224px,30px 224px,34px 224px,36px 224px,40px 224px,164px 224px,166px 224px,168px 224px,170px 224px,172px 224px,174px 224px,176px 224px,178px 224px,180px 224px,182px 224px,184px 224px,186px 224px,188px 224px,190px 224px,192px 224px,194px 224px,196px 224px,198px 224px,200px 224px,202px 224px,204px 224px,206px 224px,208px 224px,210px 224px,212px 224px,214px 224px,216px 224px,218px 224px,220px 224px,222px 224px,224px 224px,226px 224px,228px 224px,230px 224px,232px 224px,234px 224px,242px 224px,244px 224px,256px 224px,258px 224px,278px 224px,280px 224px,294px 224px,296px 224px,308px 224px,310px 224px,314px 224px,316px 224px,318px 224px,322px 224px,324px 224px,326px 224px,328px 224px,330px 224px,332px 224px,334px 224px,336px 224px,338px 224px,340px 224px,342px 224px,344px 224px,346px 224px,352px 224px,356px 224px,358px 224px,364px 224px,370px 224px,380px 224px,384px 224px,388px 224px,390px 224px,394px 224px,398px 224px,402px 224px,406px 224px,412px 224px,418px 224px,424px 224px,430px 224px,440px 224px,510px 224px,514px 224px,532px 224px,534px 224px,536px 224px,538px 224px,540px 224px,542px 224px,552px 224px,554px 224px,556px 224px,558px 224px,560px 224px,562px 224px,566px 224px,568px 224px,572px 224px,574px 224px,586px 224px,588px 224px,592px 224px,594px 224px,632px 224px,642px 224px,656px 224px,706px 224px,708px 224px,710px 224px,712px 224px,714px 224px,718px 224px,720px 224px,722px 224px,724px 224px,726px 224px,730px 224px,736px 224px,740px 224px,746px 224px,752px 224px,754px 224px,760px 224px,762px 224px,768px 224px,770px 224px,776px 224px,784px 224px,792px 224px,810px 224px,812px 224px,820px 224px,830px 224px,832px 224px,838px 224px,840px 224px,844px 224px,862px 224px,868px 224px,874px 224px,880px 224px,22px 226px,40px 226px,52px 226px,58px 226px,60px 226px,76px 226px,78px 226px,94px 226px,96px 226px,106px 226px,112px 226px,114px 226px,142px 226px,150px 226px,164px 226px,166px 226px,178px 226px,180px 226px,192px 226px,208px 226px,222px 226px,224px 226px,232px 226px,234px 226px,242px 226px,256px 226px,258px 226px,272px 226px,280px 226px,288px 226px,294px 226px,296px 226px,302px 226px,308px 226px,310px 226px,314px 226px,316px 226px,324px 226px,332px 226px,338px 226px,346px 226px,352px 226px,364px 226px,370px 226px,380px 226px,384px 226px,388px 226px,390px 226px,394px 226px,402px 226px,406px 226px,412px 226px,440px 226px,466px 226px,468px 226px,478px 226px,480px 226px,482px 226px,484px 226px,490px 226px,492px 226px,494px 226px,496px 226px,500px 226px,502px 226px,504px 226px,506px 226px,510px 226px,514px 226px,518px 226px,608px 226px,616px 226px,642px 226px,656px 226px,662px 226px,664px 226px,666px 226px,668px 226px,670px 226px,672px 226px,674px 226px,676px 226px,678px 226px,682px 226px,684px 226px,686px 226px,688px 226px,690px 226px,692px 226px,694px 226px,696px 226px,698px 226px,700px 226px,706px 226px,710px 226px,714px 226px,718px 226px,720px 226px,722px 226px,724px 226px,726px 226px,730px 226px,736px 226px,740px 226px,746px 226px,754px 226px,760px 226px,762px 226px,768px 226px,770px 226px,776px 226px,784px 226px,792px 226px,804px 226px,812px 226px,820px 226px,826px 226px,830px 226px,832px 226px,838px 226px,840px 226px,844px 226px,862px 226px,864px 226px,868px 226px,874px 226px,876px 226px,878px 226px,880px 226px,12px 228px,14px 228px,22px 228px,40px 228px,50px 228px,52px 228px,54px 228px,58px 228px,60px 228px,72px 228px,76px 228px,78px 228px,94px 228px,96px 228px,104px 228px,106px 228px,112px 228px,114px 228px,142px 228px,150px 228px,152px 228px,164px 228px,166px 228px,170px 228px,178px 228px,184px 228px,192px 228px,202px 228px,208px 228px,218px 228px,222px 228px,226px 228px,232px 228px,234px 228px,242px 228px,248px 228px,258px 228px,264px 228px,270px 228px,272px 228px,274px 228px,280px 228px,286px 228px,288px 228px,290px 228px,294px 228px,296px 228px,302px 228px,308px 228px,310px 228px,314px 228px,316px 228px,320px 228px,324px 228px,328px 228px,332px 228px,334px 228px,338px 228px,342px 228px,346px 228px,352px 228px,358px 228px,364px 228px,370px 228px,374px 228px,380px 228px,384px 228px,388px 228px,390px 228px,394px 228px,398px 228px,402px 228px,404px 228px,412px 228px,418px 228px,424px 228px,430px 228px,440px 228px,446px 228px,510px 228px,514px 228px,518px 228px,642px 228px,656px 228px,706px 228px,708px 228px,710px 228px,712px 228px,714px 228px,718px 228px,720px 228px,722px 228px,724px 228px,726px 228px,730px 228px,736px 228px,740px 228px,746px 228px,754px 228px,760px 228px,762px 228px,768px 228px,770px 228px,776px 228px,784px 228px,792px 228px,804px 228px,810px 228px,812px 228px,820px 228px,826px 228px,830px 228px,832px 228px,838px 228px,840px 228px,844px 228px,862px 228px,864px 228px,866px 228px,874px 228px,878px 228px,12px 230px,14px 230px,22px 230px,40px 230px,52px 230px,58px 230px,60px 230px,76px 230px,78px 230px,94px 230px,96px 230px,106px 230px,112px 230px,114px 230px,164px 230px,166px 230px,178px 230px,192px 230px,198px 230px,202px 230px,208px 230px,216px 230px,218px 230px,222px 230px,224px 230px,232px 230px,234px 230px,242px 230px,248px 230px,256px 230px,258px 230px,264px 230px,272px 230px,274px 230px,280px 230px,286px 230px,288px 230px,290px 230px,294px 230px,296px 230px,302px 230px,308px 230px,310px 230px,314px 230px,316px 230px,320px 230px,324px 230px,328px 230px,332px 230px,334px 230px,338px 230px,342px 230px,346px 230px,352px 230px,358px 230px,364px 230px,370px 230px,380px 230px,384px 230px,388px 230px,390px 230px,394px 230px,398px 230px,402px 230px,412px 230px,440px 230px,450px 230px,454px 230px,456px 230px,460px 230px,462px 230px,470px 230px,472px 230px,478px 230px,480px 230px,482px 230px,484px 230px,488px 230px,490px 230px,492px 230px,494px 230px,496px 230px,500px 230px,502px 230px,504px 230px,506px 230px,510px 230px,532px 230px,534px 230px,536px 230px,538px 230px,540px 230px,542px 230px,546px 230px,548px 230px,550px 230px,552px 230px,554px 230px,556px 230px,558px 230px,560px 230px,562px 230px,572px 230px,574px 230px,578px 230px,580px 230px,582px 230px,584px 230px,586px 230px,588px 230px,590px 230px,592px 230px,594px 230px,642px 230px,656px 230px,706px 230px,708px 230px,710px 230px,712px 230px,714px 230px,718px 230px,720px 230px,722px 230px,724px 230px,726px 230px,730px 230px,736px 230px,740px 230px,746px 230px,752px 230px,754px 230px,760px 230px,762px 230px,768px 230px,770px 230px,776px 230px,784px 230px,804px 230px,812px 230px,814px 230px,816px 230px,818px 230px,820px 230px,832px 230px,834px 230px,836px 230px,838px 230px,846px 230px,848px 230px,850px 230px,852px 230px,862px 230px,874px 230px,12px 232px,14px 232px,22px 232px,40px 232px,164px 232px,166px 232px,178px 232px,192px 232px,198px 232px,202px 232px,208px 232px,218px 232px,222px 232px,224px 232px,232px 232px,234px 232px,242px 232px,248px 232px,256px 232px,258px 232px,264px 232px,266px 232px,270px 232px,272px 232px,274px 232px,280px 232px,286px 232px,288px 232px,290px 232px,294px 232px,296px 232px,302px 232px,308px 232px,310px 232px,314px 232px,316px 232px,324px 232px,338px 232px,346px 232px,364px 232px,370px 232px,380px 232px,384px 232px,388px 232px,390px 232px,394px 232px,402px 232px,406px 232px,412px 232px,440px 232px,510px 232px,514px 232px,642px 232px,656px 232px,664px 232px,670px 232px,676px 232px,678px 232px,680px 232px,686px 232px,688px 232px,696px 232px,698px 232px,700px 232px,706px 232px,710px 232px,714px 232px,718px 232px,720px 232px,722px 232px,724px 232px,726px 232px,730px 232px,736px 232px,740px 232px,746px 232px,754px 232px,760px 232px,762px 232px,768px 232px,770px 232px,776px 232px,784px 232px,792px 232px,804px 232px,820px 232px,838px 232px,840px 232px,848px 232px,850px 232px,852px 232px,854px 232px,862px 232px,874px 232px,22px 234px,26px 234px,30px 234px,32px 234px,36px 234px,40px 234px,52px 234px,54px 234px,58px 234px,60px 234px,68px 234px,70px 234px,72px 234px,76px 234px,78px 234px,94px 234px,96px 234px,106px 234px,112px 234px,114px 234px,126px 234px,142px 234px,150px 234px,164px 234px,166px 234px,170px 234px,178px 234px,184px 234px,192px 234px,202px 234px,208px 234px,218px 234px,222px 234px,224px 234px,232px 234px,234px 234px,278px 234px,294px 234px,296px 234px,308px 234px,310px 234px,314px 234px,316px 234px,324px 234px,330px 234px,332px 234px,338px 234px,340px 234px,346px 234px,364px 234px,370px 234px,374px 234px,380px 234px,384px 234px,388px 234px,390px 234px,394px 234px,402px 234px,406px 234px,412px 234px,418px 234px,424px 234px,430px 234px,450px 234px,454px 234px,456px 234px,458px 234px,460px 234px,462px 234px,478px 234px,480px 234px,482px 234px,484px 234px,490px 234px,492px 234px,494px 234px,496px 234px,502px 234px,504px 234px,506px 234px,510px 234px,514px 234px,518px 234px,612px 234px,618px 234px,620px 234px,622px 234px,624px 234px,626px 234px,628px 234px,630px 234px,632px 234px,642px 234px,648px 234px,650px 234px,656px 234px,706px 234px,708px 234px,710px 234px,712px 234px,714px 234px,718px 234px,720px 234px,722px 234px,724px 234px,726px 234px,730px 234px,736px 234px,740px 234px,746px 234px,754px 234px,762px 234px,768px 234px,770px 234px,776px 234px,784px 234px,792px 234px,804px 234px,820px 234px,826px 234px,838px 234px,840px 234px,852px 234px,854px 234px !important;
}

#outer #footer h3,
#outer #footer h4,
#outer #footer p,
#outer #footer li,
#outer #footer ul,
#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited {
  color: #3a2a05 !important;
  background: transparent !important;
}

#outer #footer h3.landmark.heading {
  display: none !important;
}

#outer #footer h4.heading {
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.06em !important;
  border-bottom: 1px dotted #fffdf2 !important;
  padding-bottom: 3px !important;
  margin: 0 0 8px !important;
}

#outer #footer a:hover,
#outer #footer a:focus {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #footer input[type="submit"] {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border: 1px solid #fffdf2 !important;
  box-shadow: none !important;
}

#outer #footer input[type="submit"]:hover {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  column-gap: 3% !important;
}

#outer #main .splash>.module.news,
#outer #main .splash>.news.module,
#outer #main .splash>.module.social,
#outer #main .splash>.social.module,
#outer #main.home>.splash>.module.news,
#outer #main.home>.splash>.module.social {
  display: none !important;
}

#outer #main .splash>.favorite,
#outer #main .splash>.module.favorite,
#outer #main .splash>.favorite.module {
  display: block !important;
  order: 1 !important;
  flex: 0 0 48.5% !important;
  box-sizing: border-box !important;
  width: 48.5% !important;
  max-width: 48.5% !important;
  float: none !important;
  margin: 0 0 24px !important;
}

#outer #main .splash>.latest,
#outer #main .splash>.latest.messages,
#outer #main .splash>.messages,
#outer #main .splash>.module.messages,
#outer #main .splash>.messages.module,
#outer #main .splash>.unread,
#outer #main .splash>.module.unread,
#outer #main .splash>.inbox,
#outer #main .splash>.module.inbox {
  display: block !important;
  order: 2 !important;
  flex: 0 0 48.5% !important;
  box-sizing: border-box !important;
  width: 48.5% !important;
  max-width: 48.5% !important;
  float: none !important;
  margin: 0 0 24px !important;
}

#outer #main .splash>.random,
#outer #main .splash>.random.readings,
#outer #main .splash>.readings,
#outer #main .splash>.module.readings,
#outer #main .splash>.readings.module,
#outer #main .splash>.module.random {
  display: block !important;
  order: 3 !important;
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  float: none !important;
  clear: both !important;
  margin: 0 0 24px !important;
}

#outer #main .splash>.browse,
#outer #main .splash>.module.browse,
#outer #main .splash>.browse.module {
  order: 4 !important;
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  width: 100% !important;
  float: none !important;
  clear: both !important;
}

#outer #main .splash>.module {
  min-width: 0 !important;
}

#outer #main.filtered {
  display: flex !important;
  flex-direction: row-reverse !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 26px !important;
}

#outer #main.filtered>* {
  order: 2 !important;
  flex: 1 1 100% !important;
  min-width: 0 !important;
}

#outer #main.filtered>h2.heading,
#outer #main.filtered>h2 {
  order: 1 !important;
  flex: 1 1 100% !important;
}

#outer #main.filtered>ol.index,
#outer #main.filtered>ul.index,
#outer #main.filtered>ol.work.index,
#outer #main.filtered>ol.bookmark.index,
#outer #main.filtered>ol.series.index,
#outer #main.filtered>ol.group,
#outer #main.filtered>ul.group {
  order: 4 !important;
  flex: 999 1 420px !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  float: none !important;
  margin: 0 !important;
}

#outer #main.filtered>.filters,
#outer #main.filtered>form.filters,
#outer #main.filtered>div.filters,
#outer #main.filtered>#work-filters,
#outer #main.filtered>#bookmark-filters {
  order: 3 !important;
  flex: 1 1 246px !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  float: none !important;
  margin: 0 0 24px !important;
}

#outer #main.filtered>.filters:target,
#outer #main.filtered>.filters:focus-within,
#outer #main.filtered>#work-filters:target,
#outer #main.filtered>#work-filters:focus-within,
#outer #main.filtered>#bookmark-filters:target,
#outer #main.filtered>#bookmark-filters:focus-within {
  display: block !important;
  visibility: visible !important;
}

#outer #main.filtered>ol.pagination,
#outer #main.filtered>.pagination,
#outer #main.filtered>ol.pagination.actions {
  order: 5 !important;
  flex: 1 1 100% !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions,
#outer #main.filtered>p.narrow-shown {
  clear: both !important;
  box-sizing: border-box !important;
  margin: 10px 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  text-align: center !important;
}

#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter,
#outer #main .narrow-shown input[type="submit"] {
  display: inline-block !important;
  visibility: visible !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  clip: auto !important;
  overflow: visible !important;
  opacity: 1 !important;
  text-indent: 0 !important;
  margin: 0 auto !important;
  padding: 4px 16px !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  text-align: center !important;
  text-decoration: none !important;
  text-transform: none !important;
}

#outer #main .narrow-shown a:hover,
#outer #main .narrow-shown a:focus,
#outer #main a#go_to_filters:hover,
#outer #main a#go_to_filters:focus,
#outer #main a#go_to_sort_and_filter:hover,
#outer #main a#go_to_sort_and_filter:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #main.filtered .filters,
#outer #main.filtered #work-filters,
#outer #main.filtered #bookmark-filters {
  overflow-wrap: anywhere !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main .actions input[type="submit"],
#outer #main .submit input[type="submit"],
#outer #main p.submit input[type="submit"],
#outer #main #kudo_submit,
#outer #main .kudos_button {
  box-shadow: none !important;
}

#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main ul.work.navigation.actions button[type="submit"],
#outer #main ul.work.navigation.actions button,
#outer #main .work.navigation.actions input[type="submit"],
#outer #main ul.navigation.actions input[type="submit"],
#outer #main ul.navigation.actions button[type="submit"] {
  box-shadow: none !important;
  margin: 0 !important;
}

#outer #main ul.work.navigation.actions input[type="submit"]:focus,
#outer #main ul.work.navigation.actions button[type="submit"]:focus,
#outer #main ul.navigation.actions input[type="submit"]:focus {
  box-shadow: 0 0 0 2px #fffdf2,0 0 0 3px #a07c14 !important;
  outline: none !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer .chapter .title {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 2.6em 0 1.5em !important;
  padding: 0 0 8px !important;
  background: none !important;
  border: none !important;
  border-bottom: 1px solid #a07c14 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 17px !important;
  font-weight: normal !important;
  letter-spacing: 0.01em !important;
  line-height: 1.45 !important;
  text-align: center !important;
  overflow-wrap: anywhere !important;
}

#outer #main .chapter .title:before,
#outer #main .chapter .title:after,
#outer .chapter .title:before,
#outer .chapter .title:after {
  content: none !important;
  display: none !important;
}

#outer #main .chapter .title>a,
#outer #main .chapter .title>span,
#outer #main .chapter .title a,
#outer .chapter .title a {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-style: inherit !important;
  font-weight: inherit !important;
  line-height: inherit !important;
  letter-spacing: inherit !important;
  text-decoration: none !important;
  white-space: normal !important;
}

#outer #main .chapter .title a:hover,
#outer #main .chapter .title a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main textarea,
#outer #main textarea.comment_form,
#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main form textarea,
#outer #main #add_comment_placeholder textarea,
#outer #main .dynamic textarea {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  min-width: 0 !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main .comment_form,
#outer #main form.new_comment {
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: hidden !important;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main select {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main #new_kudo:before,
#outer #main #new_kudo:after {
  content: none !important;
  display: none !important;
  box-shadow: none !important;
}

#outer #main #kudo_submit {
  padding-left: 14px !important;
  padding-right: 14px !important;
}

#outer #main li.blurb {
  padding: 0 0 12px !important;
}

#outer #main li.blurb>* {
  margin-left: 18px !important;
  margin-right: 18px !important;
}

#outer #main li.blurb>ul.tags,
#outer #main li.blurb>ul.tags.commas,
#outer #main li.blurb>ul.meta,
#outer #main li.blurb>ul.meta.tags,
#outer #main li.blurb>ul.series,
#outer #main li.blurb>ul.actions,
#outer #main li.blurb>ol.actions,
#outer #main li.blurb>p.actions,
#outer #main li.blurb>p.status,
#outer #main li.blurb>blockquote.summary,
#outer #main li.blurb>blockquote.userstuff,
#outer #main li.blurb>div.summary,
#outer #main li.blurb>div.user,
#outer #main li.blurb>div.user.module,
#outer #main li.blurb>dl.stats,
#outer #main li.blurb>h6.heading,
#outer #main li.blurb>h6.meta.heading,
#outer #main li.blurb>p.jump {
  margin-left: 18px !important;
  margin-right: 18px !important;
}

#outer #main li.blurb>div.user,
#outer #main li.blurb>div.user.module,
#outer #main li.blurb>div.own.user.module,
#outer #main li.blurb div.own.user.module,
#outer #main .blurb div.own.user.module {
  box-sizing: border-box !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  column-gap: 12px !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  min-height: 0 !important;
  overflow: visible !important;
}

#outer #main li.blurb div.own.user.module>h5.byline.heading {
  order: 0 !important;
  flex: 0 1 auto !important;
  display: block !important;
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  min-height: 0 !important;
}

#outer #main li.blurb div.own.user.module>p.datetime {
  order: 1 !important;
  flex: 1 1 auto !important;
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main li.blurb div.own.user.module>ul.actions {
  order: 2 !important;
  flex: 0 0 auto !important;
  display: block !important;
  float: none !important;
  position: static !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 0 0 auto !important;
  padding: 0 !important;
  text-align: right !important;
}

#outer #main li.blurb div.own.user.module>ul.actions>li {
  display: inline-block !important;
  float: none !important;
  margin: 2px 0 2px 8px !important;
  padding: 0 !important;
}

#outer #main li.blurb>.header,
#outer #main li.blurb>.header.module,
#outer #main li.blurb>div.header {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb .header>p.datetime,
#outer #main .blurb .header>.datetime {
  order: 1 !important;
  position: static !important;
  display: block !important;
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  top: auto !important;
  right: auto !important;
  margin: 0 !important;
  padding: 5px 14px 4px !important;
  background: #fffdf2 !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.08em !important;
  line-height: 1.2 !important;
  text-align: right !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main .blurb .header>h4.heading,
#outer #main .blurb h4.heading {
  order: 2 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  flex: 0 0 100% !important;
  position: relative !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 6px 46px !important;
  border: none !important;
  border-top: 1px solid #a07c14 !important;
  border-bottom: 1px solid #a07c14 !important;
  background-color: #fffdf2 !important;
  background-image: linear-gradient(to bottom,#a07c14 1px,#fffdf2 1px) !important;
  background-size: 100% 3px !important;
  background-position: 0 2px !important;
  background-repeat: repeat !important;
  font-size: 0 !important;
  line-height: 18px !important;
  min-height: 18px !important;
  text-align: center !important;
}

#outer #main .blurb .header>h5.fandoms,
#outer #main .blurb h5.fandoms {
  order: 3 !important;
  display: block !important;
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 4px 14px 5px !important;
  background: #e0a800 !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #a07c14 !important;
  color: #3a2a05 !important;
  font-size: 0 !important;
  text-align: center !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag,
#outer #main .blurb h5.fandoms a:link,
#outer #main .blurb h5.fandoms a:visited {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  padding: 0 4px !important;
  text-decoration: none !important;
}

#outer #main .blurb h5.fandoms a:hover,
#outer #main .blurb h5.fandoms a:focus,
#outer #main .blurb h5.fandoms a.tag:hover,
#outer #main .blurb h5.fandoms a.tag:focus {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
}

#outer #main .blurb .header>ul.required-tags,
#outer #main .blurb ul.required-tags {
  order: 4 !important;
  display: block !important;
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 9px 14px 4px !important;
  text-align: center !important;
}

#outer #main .blurb .header>h6.landmark,
#outer #main .blurb .header>.landmark {
  order: 0 !important;
  flex: 0 0 100% !important;
}

#outer #main .blurb h4.viewed.heading {
  order: 0 !important;
  display: block !important;
  flex: 0 0 100% !important;
  width: auto !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 18px 8px !important;
  background: none !important;
  background-image: none !important;
  text-align: left !important;
  font-size: 11px !important;
  min-height: 0 !important;
}

#outer #main .blurb .user .datetime,
#outer #main .blurb .user.module .datetime,
#outer #main .blurb div.user p.datetime {
  order: 0 !important;
  position: static !important;
  display: inline-block !important;
  flex: 0 1 auto !important;
  width: auto !important;
  padding: 0 !important;
  background: none !important;
  text-align: left !important;
}

#outer #main h2.heading {
  flex-wrap: wrap !important;
}

#outer #main h2.heading:before,
#outer #main h2.heading:after {
  min-width: 0 !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:link,
#outer #main h2.heading a:visited,
#outer #main>h2.heading a,
#outer #main>h2.heading a.tag {
  display: inline !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: inherit !important;
  font-weight: inherit !important;
  letter-spacing: inherit !important;
  line-height: inherit !important;
  text-transform: none !important;
  text-decoration: none !important;
  padding: 0 !important;
  margin: 0 0.25em !important;
}

#outer #main h2.heading a:hover,
#outer #main h2.heading a:focus,
#outer #main h2.heading a.tag:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main dl.statistics,
#outer #main.stats-index dl.statistics,
#outer #main dl.statistics.meta,
#outer #main dl.meta.statistics {
  position: relative !important;
  padding: 6px 16px 8px !important;
  padding-left: 16px !important;
  min-height: 0 !important;
}

#outer #main dl.statistics:before,
#outer #main dl.statistics:after,
#outer #main.stats-index dl.meta:before,
#outer #main.stats-index dl.meta:after,
#outer #main dl.statistics.meta:before,
#outer #main dl.meta.statistics:before {
  content: none !important;
  display: none !important;
  box-shadow: none !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos {
  font-size: inherit !important;
  font-family: inherit !important;
  line-height: inherit !important;
  margin: 0 !important;
}

#outer #main .blurb dl.stats dt.kudos,
#outer #main .blurb dl.stats dd.kudos,
#outer #main .blurb .kudos {
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 10px !important;
  line-height: 1.6 !important;
  margin: 0 0.3em 0 0 !important;
}

#outer #main .blurb dl.stats dd.kudos {
  margin-right: 1.1em !important;
}

#outer #main dl.meta dd.stats,
#outer #main dl.meta dd.stats.stats {
  padding-top: 3px !important;
}

#outer #main dl.meta dd.stats dl.stats,
#outer #main dl.meta dl.stats {
  display: grid !important;
  grid-template-columns: max-content max-content !important;
  column-gap: 16px !important;
  justify-content: start !important;
  align-items: baseline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
}

#outer #main dl.meta dd.stats dl.stats dt,
#outer #main dl.meta dl.stats dt {
  grid-column: 1 !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1px 0 !important;
  border: none !important;
  background: transparent !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 1.7 !important;
  text-align: left !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dd.stats dl.stats dd,
#outer #main dl.meta dl.stats dd {
  grid-column: 2 !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 1px 0 !important;
  border: none !important;
  background: transparent !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0 !important;
  line-height: 1.7 !important;
  text-align: left !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dd.stats dl.stats dd a,
#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  color: #3a2a05 !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-style: inherit !important;
  font-weight: inherit !important;
  line-height: inherit !important;
  border: none !important;
  text-decoration: none !important;
}

#outer #main dl.meta dd.stats dl.stats dd a:hover,
#outer #main dl.meta dl.stats dd a:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main.filtered .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  position: relative !important;
  padding: 46px 16px 14px !important;
}

#outer #main.filtered .filters:before,
#outer #main #work-filters:before,
#outer #main #bookmark-filters:before {
  content: "" !important;
  display: block !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 50% !important;
  top: 8px !important;
  margin: 0 0 0 -17px !important;
  color: #3a2a05 !important;
}

#outer #main.filtered .filters:before,
#outer #main #work-filters:before,
#outer #main #bookmark-filters:before {
  box-shadow: 11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,6px 5px,7px 5px,8px 5px,9px 5px,19px 5px,20px 5px,21px 5px,22px 5px,5px 6px,6px 6px,7px 6px,21px 6px,22px 6px,23px 6px,4px 7px,5px 7px,6px 7px,22px 7px,23px 7px,24px 7px,4px 8px,5px 8px,6px 8px,22px 8px,23px 8px,24px 8px,4px 9px,5px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,16px 9px,17px 9px,18px 9px,19px 9px,20px 9px,23px 9px,24px 9px,3px 10px,4px 10px,5px 10px,8px 10px,9px 10px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,16px 10px,17px 10px,18px 10px,19px 10px,20px 10px,23px 10px,24px 10px,25px 10px,3px 11px,4px 11px,24px 11px,25px 11px,3px 12px,4px 12px,24px 12px,25px 12px,3px 13px,4px 13px,24px 13px,25px 13px,3px 14px,4px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px,17px 14px,18px 14px,24px 14px,25px 14px,3px 15px,4px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px,16px 15px,17px 15px,18px 15px,24px 15px,25px 15px,3px 16px,4px 16px,5px 16px,23px 16px,24px 16px,25px 16px,4px 17px,5px 17px,23px 17px,24px 17px,4px 18px,5px 18px,6px 18px,22px 18px,23px 18px,24px 18px,4px 19px,5px 19px,6px 19px,12px 19px,13px 19px,14px 19px,15px 19px,16px 19px,22px 19px,23px 19px,24px 19px,5px 20px,6px 20px,7px 20px,12px 20px,13px 20px,14px 20px,15px 20px,16px 20px,21px 20px,22px 20px,23px 20px,6px 21px,7px 21px,8px 21px,9px 21px,19px 21px,20px 21px,21px 21px,22px 21px,23px 21px,24px 21px,7px 22px,8px 22px,9px 22px,10px 22px,11px 22px,17px 22px,18px 22px,19px 22px,20px 22px,21px 22px,22px 22px,23px 22px,24px 22px,25px 22px,8px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,15px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,22px 23px,23px 23px,24px 23px,25px 23px,26px 23px,11px 24px,12px 24px,13px 24px,14px 24px,15px 24px,16px 24px,17px 24px,23px 24px,24px 24px,25px 24px,26px 24px,27px 24px,24px 25px,25px 25px,26px 25px,27px 25px,28px 25px,25px 26px,26px 26px,27px 26px,28px 26px,29px 26px,26px 27px,27px 27px,28px 27px,29px 27px,30px 27px,27px 28px,28px 28px,29px 28px,30px 28px,31px 28px,28px 29px,29px 29px,30px 29px,31px 29px,32px 29px,29px 30px,30px 30px,30px 31px !important;
}

#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  position: relative !important;
  padding: 4px 16px 4px 32px !important;
}

#outer #main a#go_to_filters:before,
#outer #main a#go_to_sort_and_filter:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 10px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  box-shadow: 5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,4px 3px,10px 3px,3px 4px,11px 4px,3px 5px,11px 5px,3px 6px,11px 6px,4px 7px,10px 7px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,9px 9px,10px 9px,11px 9px,10px 10px,11px 10px,12px 10px,11px 11px,12px 11px,13px 11px,12px 12px,13px 12px,14px 12px,13px 13px,14px 13px,15px 13px,14px 14px,15px 14px !important;
}

#outer #main a#go_to_filters:hover:before,
#outer #main a#go_to_filters:focus:before,
#outer #main a#go_to_sort_and_filter:hover:before {
  color: #3a2a05 !important;
}

#outer #main.filtered>ol.pagination:first-of-type,
#outer #main.filtered>.pagination:first-of-type,
#outer #main.filtered>ol.pagination.actions:first-of-type {
  order: 2 !important;
}

#outer #main a#go_to_filters:before,
#outer #main a#go_to_sort_and_filter:before,
#outer #main ul.navigation.actions li.search>a:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,3px 3px,4px 3px,11px 3px,12px 3px,2px 4px,3px 4px,12px 4px,13px 4px,2px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,13px 5px,2px 6px,13px 6px,2px 7px,6px 7px,7px 7px,8px 7px,9px 7px,13px 7px,2px 8px,13px 8px,2px 9px,7px 9px,8px 9px,13px 9px,2px 10px,3px 10px,12px 10px,13px 10px,3px 11px,4px 11px,11px 11px,12px 11px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,13px 12px,14px 12px,13px 13px,14px 13px,15px 13px,14px 14px,15px 14px,16px 14px,15px 15px,16px 15px !important;
}

#outer #main ul.navigation.actions li.search>a {
  position: relative !important;
}

#outer #main ul.navigation.actions li.search>a:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 10px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
}

#outer #main ul.navigation.actions li.search>a:hover:before,
#outer #main ul.navigation.actions li.search>a:focus:before {
  color: #3a2a05 !important;
}

#outer #main .blurb h4.heading {
  line-height: 21px !important;
  min-height: 21px !important;
}

#outer #main .blurb h4.heading a,
#outer #main .blurb h4.heading a:link,
#outer #main .blurb h4.heading a:visited,
#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:first-of-type {
  font-size: 16px !important;
  line-height: 21px !important;
}

#outer #main .blurb h4.heading:before {
  top: 11px !important;
}

#outer #main #work-filters p.submit,
#outer #main #bookmark-filters p.submit,
#outer #main.filtered .filters p.submit,
#outer #main #work-filters .submit.actions,
#outer #main #bookmark-filters .submit.actions,
#outer #main.filtered .filters .submit.actions {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  text-align: center !important;
}

#outer #main #work-filters input[type="submit"],
#outer #main #bookmark-filters input[type="submit"],
#outer #main.filtered .filters input[type="submit"] {
  display: inline-block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 auto !important;
  padding: 4px 20px !important;
  text-align: center !important;
}

#outer #main #work-filters ul li,
#outer #main #bookmark-filters ul li,
#outer #main.filtered .filters ul li,
#outer #main #work-filters ol li,
#outer #main #bookmark-filters ol li,
#outer #main.filtered .filters ol li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 2px !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main>ul.navigation.actions>li,
#outer #main>ul.navigation.actions>li.search,
#outer #main>ul.navigation.actions>li.rss {
  display: inline-block !important;
  float: none !important;
  vertical-align: top !important;
  margin: 0 0 6px 6px !important;
  padding: 0 !important;
}

#outer #main>ul.navigation.actions>li>a,
#outer #main>ul.navigation.actions>li>span,
#outer #main>ul.navigation.actions>li>span.current,
#outer #main>ul.navigation.actions>li>a.current,
#outer #main>ul.navigation.actions>li>a.rss {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: 28px !important;
  min-height: 28px !important;
  vertical-align: top !important;
  margin: 0 !important;
  padding: 0 16px !important;
  line-height: 26px !important;
  white-space: nowrap !important;
}

#outer #main>ul.navigation.actions>li.search>a {
  padding: 0 16px 0 32px !important;
}

#outer #main>.flash.notice,
#outer #main>.flash.caution,
#outer #main>.flash.error,
#outer #main>.flash.alert,
#outer #main .flash.kudos_notice,
#outer #main .flash.comment_notice,
#outer #main .flash.kudos_error,
#outer #main .flash.comment_error,
#outer #main p.muted.notice,
#outer #main>p.notice,
#outer #main>div.notice,
#outer #main>.caution {
  position: relative !important;
  padding-left: 68px !important;
  min-height: 46px !important;
}

#outer #main>.flash.notice:before,
#outer #main>.flash.caution:before,
#outer #main>.flash.error:before,
#outer #main>.flash.alert:before,
#outer #main .flash.kudos_notice:before,
#outer #main .flash.comment_notice:before,
#outer #main .flash.kudos_error:before,
#outer #main .flash.comment_error:before,
#outer #main p.muted.notice:before,
#outer #main>p.notice:before,
#outer #main>div.notice:before,
#outer #main>.caution:before {
  content: "" !important;
  display: block !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 16px !important;
  top: 12px !important;
  margin: 0 !important;
  font-size: 0 !important;
  letter-spacing: 0 !important;
  color: #3a2a05 !important;
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,17px 1px,18px 1px,19px 1px,20px 1px,21px 1px,22px 1px,23px 1px,24px 1px,25px 1px,26px 1px,27px 1px,28px 1px,29px 1px,30px 1px,31px 1px,32px 1px,1px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,19px 2px,20px 2px,21px 2px,22px 2px,23px 2px,24px 2px,25px 2px,26px 2px,27px 2px,28px 2px,29px 2px,30px 2px,31px 2px,32px 2px,1px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,19px 3px,20px 3px,21px 3px,22px 3px,23px 3px,24px 3px,25px 3px,26px 3px,27px 3px,28px 3px,29px 3px,30px 3px,31px 3px,32px 3px,1px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,22px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,28px 4px,29px 4px,30px 4px,31px 4px,32px 4px,1px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,19px 5px,20px 5px,21px 5px,22px 5px,23px 5px,24px 5px,25px 5px,26px 5px,27px 5px,28px 5px,29px 5px,30px 5px,31px 5px,32px 5px,1px 6px,6px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,17px 6px,18px 6px,26px 6px,27px 6px,28px 6px,29px 6px,30px 6px,31px 6px,32px 6px,1px 7px,6px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,28px 7px,29px 7px,30px 7px,31px 7px,32px 7px,1px 8px,6px 8px,11px 8px,12px 8px,13px 8px,14px 8px,15px 8px,29px 8px,30px 8px,31px 8px,32px 8px,1px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,29px 9px,30px 9px,31px 9px,32px 9px,1px 10px,11px 10px,12px 10px,13px 10px,14px 10px,21px 10px,22px 10px,23px 10px,30px 10px,31px 10px,32px 10px,1px 11px,11px 11px,12px 11px,13px 11px,14px 11px,21px 11px,22px 11px,23px 11px,30px 11px,31px 11px,32px 11px,1px 12px,11px 12px,12px 12px,13px 12px,14px 12px,21px 12px,22px 12px,23px 12px,30px 12px,31px 12px,32px 12px,1px 13px,11px 13px,12px 13px,13px 13px,14px 13px,21px 13px,22px 13px,23px 13px,30px 13px,31px 13px,32px 13px,1px 14px,11px 14px,12px 14px,13px 14px,14px 14px,21px 14px,22px 14px,23px 14px,30px 14px,31px 14px,32px 14px,1px 15px,11px 15px,12px 15px,13px 15px,14px 15px,21px 15px,22px 15px,23px 15px,30px 15px,31px 15px,32px 15px,1px 16px,11px 16px,12px 16px,13px 16px,14px 16px,21px 16px,22px 16px,23px 16px,30px 16px,31px 16px,32px 16px,1px 17px,11px 17px,12px 17px,13px 17px,14px 17px,21px 17px,22px 17px,23px 17px,30px 17px,31px 17px,32px 17px,1px 18px,11px 18px,12px 18px,13px 18px,14px 18px,21px 18px,22px 18px,23px 18px,30px 18px,31px 18px,32px 18px,1px 19px,11px 19px,12px 19px,13px 19px,14px 19px,21px 19px,22px 19px,23px 19px,30px 19px,31px 19px,32px 19px,1px 20px,11px 20px,12px 20px,13px 20px,14px 20px,21px 20px,22px 20px,23px 20px,30px 20px,31px 20px,32px 20px,1px 21px,7px 21px,8px 21px,9px 21px,10px 21px,11px 21px,12px 21px,13px 21px,14px 21px,30px 21px,31px 21px,32px 21px,1px 22px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,21px 22px,22px 22px,23px 22px,30px 22px,31px 22px,32px 22px,1px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,21px 23px,22px 23px,23px 23px,30px 23px,31px 23px,32px 23px,1px 24px,9px 24px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,21px 24px,22px 24px,23px 24px,29px 24px,30px 24px,31px 24px,32px 24px,1px 25px,9px 25px,10px 25px,11px 25px,12px 25px,13px 25px,14px 25px,29px 25px,30px 25px,31px 25px,32px 25px,1px 26px,9px 26px,10px 26px,11px 26px,12px 26px,13px 26px,28px 26px,29px 26px,30px 26px,31px 26px,32px 26px,1px 27px,6px 27px,7px 27px,8px 27px,9px 27px,10px 27px,11px 27px,26px 27px,27px 27px,28px 27px,29px 27px,30px 27px,31px 27px,32px 27px,1px 28px,9px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,22px 28px,23px 28px,24px 28px,25px 28px,26px 28px,27px 28px,28px 28px,29px 28px,30px 28px,31px 28px,32px 28px,1px 29px,9px 29px,10px 29px,11px 29px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,19px 29px,20px 29px,21px 29px,22px 29px,23px 29px,24px 29px,25px 29px,26px 29px,27px 29px,28px 29px,29px 29px,30px 29px,31px 29px,32px 29px,1px 30px,9px 30px,10px 30px,11px 30px,12px 30px,13px 30px,14px 30px,15px 30px,16px 30px,17px 30px,18px 30px,19px 30px,20px 30px,21px 30px,22px 30px,23px 30px,24px 30px,25px 30px,26px 30px,27px 30px,28px 30px,29px 30px,30px 30px,31px 30px,32px 30px,1px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px,25px 31px,26px 31px,27px 31px,28px 31px,29px 31px,30px 31px,31px 31px,32px 31px,1px 32px,2px 32px,3px 32px,4px 32px,5px 32px,6px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px,26px 32px,27px 32px,28px 32px,29px 32px,30px 32px,31px 32px,32px 32px !important;
}

#outer #main.filtered .filters .filters,
#outer #main #work-filters .filters,
#outer #main #bookmark-filters .filters,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset,
#outer #main.filtered>.filters fieldset {
  position: static !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  min-height: 0 !important;
}

#outer #main.filtered .filters .filters:before,
#outer #main #work-filters .filters:before,
#outer #main #bookmark-filters .filters:before,
#outer #main #work-filters fieldset:before,
#outer #main #bookmark-filters fieldset:before,
#outer #main.filtered>.filters fieldset:before {
  content: none !important;
  display: none !important;
  box-shadow: none !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/works"]:before {
  box-shadow: 3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,3px 3px,12px 3px,13px 3px,3px 4px,12px 4px,14px 4px,3px 5px,12px 5px,13px 5px,14px 5px,15px 5px,3px 6px,15px 6px,3px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,15px 7px,3px 8px,15px 8px,3px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,15px 9px,3px 10px,15px 10px,3px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,15px 11px,3px 12px,15px 12px,3px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,15px 13px,3px 14px,15px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/collections"]:before {
  box-shadow: 3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,3px 4px,7px 4px,3px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,3px 7px,15px 7px,3px 8px,15px 8px,3px 9px,15px 9px,3px 10px,15px 10px,3px 11px,15px 11px,3px 12px,15px 12px,3px 13px,15px 13px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #dashboard ul.navigation.actions li a[href*="/skins"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,2px 4px,3px 4px,4px 4px,5px 4px,8px 4px,9px 4px,12px 4px,13px 4px,14px 4px,15px 4px,2px 5px,3px 5px,4px 5px,5px 5px,8px 5px,9px 5px,12px 5px,13px 5px,14px 5px,15px 5px,2px 6px,3px 6px,6px 6px,7px 6px,10px 6px,11px 6px,14px 6px,15px 6px,2px 7px,3px 7px,6px 7px,7px 7px,10px 7px,11px 7px,14px 7px,15px 7px,2px 8px,3px 8px,4px 8px,5px 8px,8px 8px,9px 8px,12px 8px,13px 8px,14px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,8px 9px,9px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,3px 10px,6px 10px,7px 10px,10px 10px,11px 10px,14px 10px,15px 10px,2px 11px,3px 11px,6px 11px,7px 11px,10px 11px,11px 11px,14px 11px,15px 11px,2px 12px,3px 12px,4px 12px,5px 12px,8px 12px,9px 12px,12px 12px,13px 12px,14px 12px,15px 12px,2px 13px,3px 13px,4px 13px,5px 13px,8px 13px,9px 13px,12px 13px,13px 13px,14px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/works/drafts"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/drafts"]:before {
  box-shadow: 3px 2px,4px 2px,6px 2px,7px 2px,9px 2px,10px 2px,12px 2px,13px 2px,15px 2px,3px 3px,15px 3px,3px 4px,15px 4px,3px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,15px 6px,3px 7px,15px 7px,3px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,15px 9px,3px 10px,15px 10px,3px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,15px 12px,3px 13px,15px 13px,3px 15px,4px 15px,6px 15px,7px 15px,9px 15px,10px 15px,12px 15px,13px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/series"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,7px 2px,8px 2px,9px 2px,10px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,5px 3px,7px 3px,10px 3px,12px 3px,15px 3px,2px 4px,5px 4px,7px 4px,10px 4px,12px 4px,15px 4px,2px 5px,3px 5px,4px 5px,5px 5px,7px 5px,8px 5px,9px 5px,10px 5px,12px 5px,13px 5px,14px 5px,15px 5px,2px 6px,5px 6px,7px 6px,10px 6px,12px 6px,15px 6px,2px 7px,5px 7px,7px 7px,10px 7px,12px 7px,15px 7px,2px 8px,5px 8px,7px 8px,10px 8px,12px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,7px 9px,8px 9px,9px 9px,10px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,5px 10px,7px 10px,10px 10px,12px 10px,15px 10px,2px 11px,5px 11px,7px 11px,10px 11px,12px 11px,15px 11px,2px 12px,5px 12px,7px 12px,10px 12px,12px 12px,15px 12px,2px 13px,3px 13px,4px 13px,5px 13px,7px 13px,8px 13px,9px 13px,10px 13px,12px 13px,13px 13px,14px 13px,15px 13px,1px 14px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/inbox"]:before {
  box-shadow: 5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,5px 3px,6px 3px,15px 3px,16px 3px,5px 4px,7px 4px,14px 4px,16px 4px,5px 5px,8px 5px,13px 5px,16px 5px,5px 6px,9px 6px,12px 6px,16px 6px,5px 7px,10px 7px,11px 7px,16px 7px,1px 8px,2px 8px,3px 8px,4px 8px,5px 8px,6px 8px,7px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,16px 8px,1px 9px,2px 9px,11px 9px,12px 9px,16px 9px,1px 10px,3px 10px,10px 10px,12px 10px,16px 10px,1px 11px,4px 11px,9px 11px,12px 11px,13px 11px,14px 11px,15px 11px,16px 11px,1px 12px,5px 12px,8px 12px,12px 12px,1px 13px,6px 13px,7px 13px,12px 13px,1px 14px,12px 14px,1px 15px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/subscriptions"]:before {
  box-shadow: 8px 2px,9px 2px,7px 3px,8px 3px,9px 3px,10px 3px,6px 4px,7px 4px,10px 4px,11px 4px,6px 5px,11px 5px,5px 6px,12px 6px,5px 7px,12px 7px,4px 8px,13px 8px,4px 9px,13px 9px,3px 10px,14px 10px,3px 11px,14px 11px,2px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,7px 14px,8px 14px,9px 14px,10px 14px,8px 15px,9px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/signups"]:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,3px 4px,6px 4px,7px 4px,8px 4px,9px 4px,15px 4px,3px 5px,15px 5px,3px 6px,12px 6px,13px 6px,15px 6px,3px 7px,11px 7px,12px 7px,15px 7px,3px 8px,10px 8px,11px 8px,15px 8px,3px 9px,9px 9px,10px 9px,15px 9px,3px 10px,5px 10px,6px 10px,8px 10px,9px 10px,15px 10px,3px 11px,6px 11px,7px 11px,8px 11px,15px 11px,3px 12px,7px 12px,8px 12px,15px 12px,3px 13px,15px 13px,3px 14px,15px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/assignments"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,2px 3px,15px 3px,2px 4px,4px 4px,5px 4px,6px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,15px 4px,2px 5px,4px 5px,6px 5px,15px 5px,2px 6px,4px 6px,5px 6px,6px 6px,15px 6px,2px 7px,15px 7px,2px 8px,4px 8px,5px 8px,6px 8px,8px 8px,9px 8px,10px 8px,11px 8px,12px 8px,15px 8px,2px 9px,4px 9px,6px 9px,15px 9px,2px 10px,4px 10px,5px 10px,6px 10px,15px 10px,2px 11px,15px 11px,2px 12px,4px 12px,5px 12px,6px 12px,8px 12px,9px 12px,10px 12px,11px 12px,15px 12px,2px 13px,4px 13px,6px 13px,15px 13px,2px 14px,4px 14px,5px 14px,6px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/claims"]:before {
  box-shadow: 4px 1px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,4px 8px,5px 8px,6px 8px,4px 9px,4px 10px,4px 11px,4px 12px,4px 13px,4px 14px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/related_works"]:before {
  box-shadow: 2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,2px 3px,6px 3px,2px 4px,6px 4px,2px 5px,3px 5px,4px 5px,5px 5px,6px 5px,4px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,15px 7px,4px 8px,10px 8px,15px 8px,4px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,4px 10px,4px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px,15px 11px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,15px 12px,10px 13px,15px 13px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/gifts"]:before {
  box-shadow: 5px 2px,6px 2px,11px 2px,12px 2px,4px 3px,7px 3px,10px 3px,13px 3px,4px 4px,8px 4px,9px 4px,13px 4px,5px 5px,6px 5px,8px 5px,9px 5px,11px 5px,12px 5px,2px 6px,3px 6px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,2px 7px,8px 7px,9px 7px,15px 7px,2px 8px,8px 8px,9px 8px,15px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,2px 10px,8px 10px,9px 10px,15px 10px,2px 11px,8px 11px,9px 11px,15px 11px,2px 12px,8px 12px,9px 12px,15px 12px,2px 13px,8px 13px,9px 13px,15px 13px,2px 14px,8px 14px,9px 14px,15px 14px,2px 15px,3px 15px,4px 15px,5px 15px,6px 15px,7px 15px,8px 15px,9px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/profile"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/pseuds"]:before {
  box-shadow: 1px 2px,2px 2px,3px 2px,4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,1px 3px,16px 3px,1px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,16px 4px,1px 5px,3px 5px,14px 5px,16px 5px,1px 6px,3px 6px,5px 6px,6px 6px,11px 6px,12px 6px,14px 6px,16px 6px,1px 7px,3px 7px,5px 7px,6px 7px,11px 7px,12px 7px,14px 7px,16px 7px,1px 8px,3px 8px,14px 8px,16px 8px,1px 9px,3px 9px,6px 9px,11px 9px,14px 9px,16px 9px,1px 10px,3px 10px,7px 10px,8px 10px,9px 10px,10px 10px,14px 10px,16px 10px,1px 11px,3px 11px,14px 11px,16px 11px,1px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,16px 12px,1px 13px,16px 13px,1px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,16px 14px,1px 15px,16px 15px,1px 16px,2px 16px,3px 16px,4px 16px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/bookmarks"]:before {
  box-shadow: 4px 2px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,4px 3px,13px 3px,4px 4px,13px 4px,4px 5px,13px 5px,4px 6px,13px 6px,4px 7px,13px 7px,4px 8px,13px 8px,4px 9px,13px 9px,4px 10px,8px 10px,9px 10px,13px 10px,4px 11px,7px 11px,10px 11px,13px 11px,4px 12px,6px 12px,11px 12px,13px 12px,4px 13px,5px 13px,12px 13px,13px 13px,4px 14px,13px 14px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/readings"]:before {
  box-shadow: 7px 2px,8px 2px,9px 2px,10px 2px,7px 3px,8px 3px,9px 3px,10px 3px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,4px 5px,5px 5px,12px 5px,13px 5px,3px 6px,4px 6px,13px 6px,14px 6px,3px 7px,8px 7px,14px 7px,2px 8px,8px 8px,15px 8px,2px 9px,8px 9px,9px 9px,10px 9px,11px 9px,15px 9px,3px 10px,14px 10px,3px 11px,4px 11px,13px 11px,14px 11px,4px 12px,5px 12px,12px 12px,13px 12px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,10px 13px,11px 13px,12px 13px,7px 14px,8px 14px,9px 14px,10px 14px,7px 15px,8px 15px,9px 15px,10px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/preferences"]:before {
  box-shadow: 5px 3px,6px 3px,2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,5px 5px,6px 5px,11px 8px,12px 8px,2px 9px,3px 9px,4px 9px,5px 9px,6px 9px,7px 9px,8px 9px,9px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,15px 9px,11px 10px,12px 10px,8px 13px,9px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,8px 15px,9px 15px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/stats"]:before {
  box-shadow: 2px 2px,2px 3px,2px 4px,10px 4px,11px 4px,2px 5px,10px 5px,11px 5px,2px 6px,6px 6px,7px 6px,10px 6px,11px 6px,2px 7px,6px 7px,7px 7px,10px 7px,11px 7px,2px 8px,6px 8px,7px 8px,10px 8px,11px 8px,14px 8px,15px 8px,2px 9px,6px 9px,7px 9px,10px 9px,11px 9px,14px 9px,15px 9px,2px 10px,4px 10px,5px 10px,7px 10px,8px 10px,10px 10px,11px 10px,14px 10px,15px 10px,2px 11px,4px 11px,5px 11px,7px 11px,8px 11px,10px 11px,11px 11px,14px 11px,15px 11px,2px 12px,4px 12px,5px 12px,7px 12px,8px 12px,10px 12px,11px 12px,14px 12px,15px 12px,2px 13px,4px 13px,5px 13px,7px 13px,8px 13px,10px 13px,11px 13px,14px 13px,15px 13px,2px 14px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px !important;
}

#outer #dashboard ul.navigation.actions li a[href$="/creatorships"]:before {
  box-shadow: 7px 2px,8px 2px,6px 3px,9px 3px,6px 4px,9px 4px,6px 5px,9px 5px,6px 6px,9px 6px,6px 7px,9px 7px,10px 7px,11px 7px,6px 8px,9px 8px,12px 8px,13px 8px,6px 9px,9px 9px,12px 9px,14px 9px,3px 10px,4px 10px,6px 10px,13px 10px,15px 10px,2px 11px,5px 11px,6px 11px,14px 11px,2px 12px,14px 12px,3px 13px,14px 13px,3px 14px,13px 14px,4px 15px,12px 15px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px !important;
}

#outer #main.filtered>.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  padding: 62px 16px 14px !important;
}

#outer #main.filtered>.filters:before,
#outer #main #work-filters:before,
#outer #main #bookmark-filters:before {
  margin: 0 0 0 -25px !important;
  top: 8px !important;
  box-shadow: 3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,19px 4px,20px 4px,21px 4px,22px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,28px 4px,29px 4px,30px 4px,31px 4px,32px 4px,33px 4px,34px 4px,35px 4px,36px 4px,37px 4px,38px 4px,39px 4px,40px 4px,41px 4px,42px 4px,43px 4px,44px 4px,45px 4px,46px 4px,3px 5px,46px 5px,3px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,37px 6px,38px 6px,39px 6px,40px 6px,41px 6px,42px 6px,43px 6px,46px 6px,3px 7px,6px 7px,12px 7px,15px 7px,16px 7px,17px 7px,18px 7px,19px 7px,20px 7px,21px 7px,22px 7px,23px 7px,24px 7px,25px 7px,26px 7px,27px 7px,28px 7px,29px 7px,30px 7px,31px 7px,32px 7px,33px 7px,34px 7px,37px 7px,43px 7px,46px 7px,3px 8px,6px 8px,12px 8px,37px 8px,43px 8px,46px 8px,3px 9px,6px 9px,12px 9px,15px 9px,16px 9px,17px 9px,18px 9px,19px 9px,20px 9px,21px 9px,22px 9px,23px 9px,24px 9px,25px 9px,26px 9px,27px 9px,28px 9px,29px 9px,30px 9px,31px 9px,32px 9px,33px 9px,34px 9px,37px 9px,43px 9px,46px 9px,3px 10px,6px 10px,12px 10px,37px 10px,43px 10px,46px 10px,3px 11px,6px 11px,12px 11px,15px 11px,16px 11px,17px 11px,18px 11px,19px 11px,20px 11px,21px 11px,22px 11px,23px 11px,24px 11px,25px 11px,26px 11px,27px 11px,28px 11px,29px 11px,30px 11px,31px 11px,32px 11px,33px 11px,34px 11px,37px 11px,43px 11px,46px 11px,3px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,37px 12px,38px 12px,39px 12px,40px 12px,41px 12px,42px 12px,43px 12px,46px 12px,3px 13px,46px 13px,3px 14px,4px 14px,5px 14px,6px 14px,7px 14px,8px 14px,9px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,16px 14px,17px 14px,18px 14px,19px 14px,20px 14px,21px 14px,22px 14px,23px 14px,24px 14px,25px 14px,26px 14px,27px 14px,28px 14px,29px 14px,30px 14px,31px 14px,32px 14px,33px 14px,34px 14px,35px 14px,36px 14px,37px 14px,38px 14px,39px 14px,40px 14px,41px 14px,42px 14px,43px 14px,44px 14px,45px 14px,46px 14px,3px 15px,46px 15px,3px 16px,46px 16px,3px 17px,46px 17px,3px 18px,11px 18px,12px 18px,13px 18px,14px 18px,15px 18px,16px 18px,17px 18px,46px 18px,3px 19px,11px 19px,12px 19px,13px 19px,14px 19px,15px 19px,16px 19px,17px 19px,46px 19px,3px 20px,11px 20px,12px 20px,16px 20px,17px 20px,46px 20px,3px 21px,11px 21px,12px 21px,16px 21px,17px 21px,46px 21px,3px 22px,7px 22px,8px 22px,9px 22px,10px 22px,11px 22px,12px 22px,13px 22px,14px 22px,15px 22px,16px 22px,17px 22px,18px 22px,19px 22px,20px 22px,21px 22px,22px 22px,23px 22px,24px 22px,25px 22px,26px 22px,27px 22px,28px 22px,29px 22px,30px 22px,31px 22px,32px 22px,33px 22px,34px 22px,35px 22px,36px 22px,37px 22px,38px 22px,39px 22px,40px 22px,41px 22px,42px 22px,46px 22px,3px 23px,7px 23px,8px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,15px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,21px 23px,22px 23px,23px 23px,24px 23px,25px 23px,26px 23px,27px 23px,28px 23px,29px 23px,30px 23px,31px 23px,32px 23px,33px 23px,34px 23px,35px 23px,36px 23px,37px 23px,38px 23px,39px 23px,40px 23px,41px 23px,42px 23px,46px 23px,3px 24px,11px 24px,12px 24px,16px 24px,17px 24px,46px 24px,3px 25px,11px 25px,12px 25px,16px 25px,17px 25px,46px 25px,3px 26px,11px 26px,12px 26px,13px 26px,14px 26px,15px 26px,16px 26px,17px 26px,46px 26px,3px 27px,11px 27px,12px 27px,13px 27px,14px 27px,15px 27px,16px 27px,17px 27px,29px 27px,30px 27px,31px 27px,32px 27px,33px 27px,34px 27px,35px 27px,46px 27px,3px 28px,29px 28px,30px 28px,31px 28px,32px 28px,33px 28px,34px 28px,35px 28px,46px 28px,3px 29px,29px 29px,30px 29px,34px 29px,35px 29px,46px 29px,3px 30px,29px 30px,30px 30px,34px 30px,35px 30px,46px 30px,3px 31px,7px 31px,8px 31px,9px 31px,10px 31px,11px 31px,12px 31px,13px 31px,14px 31px,15px 31px,16px 31px,17px 31px,18px 31px,19px 31px,20px 31px,21px 31px,22px 31px,23px 31px,24px 31px,25px 31px,26px 31px,27px 31px,28px 31px,29px 31px,30px 31px,31px 31px,32px 31px,33px 31px,34px 31px,35px 31px,36px 31px,37px 31px,38px 31px,39px 31px,40px 31px,41px 31px,42px 31px,46px 31px,3px 32px,7px 32px,8px 32px,9px 32px,10px 32px,11px 32px,12px 32px,13px 32px,14px 32px,15px 32px,16px 32px,17px 32px,18px 32px,19px 32px,20px 32px,21px 32px,22px 32px,23px 32px,24px 32px,25px 32px,26px 32px,27px 32px,28px 32px,29px 32px,30px 32px,31px 32px,32px 32px,33px 32px,34px 32px,35px 32px,36px 32px,37px 32px,38px 32px,39px 32px,40px 32px,41px 32px,42px 32px,46px 32px,3px 33px,29px 33px,30px 33px,34px 33px,35px 33px,46px 33px,3px 34px,29px 34px,30px 34px,34px 34px,35px 34px,46px 34px,3px 35px,29px 35px,30px 35px,31px 35px,32px 35px,33px 35px,34px 35px,35px 35px,46px 35px,3px 36px,20px 36px,21px 36px,22px 36px,23px 36px,24px 36px,25px 36px,26px 36px,29px 36px,30px 36px,31px 36px,32px 36px,33px 36px,34px 36px,35px 36px,46px 36px,3px 37px,20px 37px,21px 37px,22px 37px,23px 37px,24px 37px,25px 37px,26px 37px,46px 37px,3px 38px,20px 38px,21px 38px,25px 38px,26px 38px,46px 38px,3px 39px,20px 39px,21px 39px,25px 39px,26px 39px,46px 39px,3px 40px,7px 40px,8px 40px,9px 40px,10px 40px,11px 40px,12px 40px,13px 40px,14px 40px,15px 40px,16px 40px,17px 40px,18px 40px,19px 40px,20px 40px,21px 40px,22px 40px,23px 40px,24px 40px,25px 40px,26px 40px,27px 40px,28px 40px,29px 40px,30px 40px,31px 40px,32px 40px,33px 40px,34px 40px,35px 40px,36px 40px,37px 40px,38px 40px,39px 40px,40px 40px,41px 40px,42px 40px,46px 40px,3px 41px,7px 41px,8px 41px,9px 41px,10px 41px,11px 41px,12px 41px,13px 41px,14px 41px,15px 41px,16px 41px,17px 41px,18px 41px,19px 41px,20px 41px,21px 41px,22px 41px,23px 41px,24px 41px,25px 41px,26px 41px,27px 41px,28px 41px,29px 41px,30px 41px,31px 41px,32px 41px,33px 41px,34px 41px,35px 41px,36px 41px,37px 41px,38px 41px,39px 41px,40px 41px,41px 41px,42px 41px,46px 41px,3px 42px,20px 42px,21px 42px,25px 42px,26px 42px,46px 42px,3px 43px,20px 43px,21px 43px,25px 43px,26px 43px,46px 43px,3px 44px,20px 44px,21px 44px,22px 44px,23px 44px,24px 44px,25px 44px,26px 44px,46px 44px,3px 45px,4px 45px,5px 45px,6px 45px,7px 45px,8px 45px,9px 45px,10px 45px,11px 45px,12px 45px,13px 45px,14px 45px,15px 45px,16px 45px,17px 45px,18px 45px,19px 45px,20px 45px,21px 45px,22px 45px,23px 45px,24px 45px,25px 45px,26px 45px,27px 45px,28px 45px,29px 45px,30px 45px,31px 45px,32px 45px,33px 45px,34px 45px,35px 45px,36px 45px,37px 45px,38px 45px,39px 45px,40px 45px,41px 45px,42px 45px,43px 45px,44px 45px,45px 45px,46px 45px !important;
}

#outer #main .listbox li.blurb h4.heading,
#outer #main li.blurb h4.heading {
  color: #3a2a05 !important;
}

#outer #main .listbox li.blurb h4.heading a,
#outer #main .listbox li.blurb h4.heading a[rel="author"],
#outer #main li.blurb h4.heading a,
#outer #main li.blurb h4.heading a[rel="author"] {
  background-color: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  padding: 0 8px !important;
}

#outer #main .listbox li.blurb h4.heading a:hover,
#outer #main .listbox li.blurb h4.heading a:focus,
#outer #main li.blurb h4.heading a:hover,
#outer #main li.blurb h4.heading a:focus {
  background-color: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main .listbox li.blurb h4.viewed.heading,
#outer #main li.blurb h4.viewed.heading,
#outer #main .listbox li.blurb h4.viewed.heading span,
#outer #main li.blurb h4.viewed.heading span,
#outer #main li.blurb .user.module,
#outer #main li.blurb .user.module a {
  color: #3a2a05 !important;
}

#outer #main li.reading .user.module,
#outer #main .listbox li.reading .user.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 12px !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 10px 18px 0 !important;
  padding: 8px 0 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px dotted #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  min-height: 0 !important;
  overflow: visible !important;
}

#outer #main li.reading .user.module h4.viewed.heading {
  order: 1 !important;
  flex: 1 1 180px !important;
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  background-image: none !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 11px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  letter-spacing: 0 !important;
  text-align: left !important;
  min-height: 0 !important;
}

#outer #main li.reading .user.module ul.actions {
  order: 2 !important;
  flex: 0 0 auto !important;
  display: block !important;
  float: none !important;
  position: static !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  text-align: right !important;
}

#outer #main li.reading .user.module ul.actions>li {
  display: inline-block !important;
  float: none !important;
  margin: 0 0 0 8px !important;
  padding: 0 !important;
}

#outer #main li.reading .user.module form,
#outer #main li.reading .user.module fieldset,
#outer #main li.reading .user.module p,
#outer #main li.reading .user.module div {
  display: inline !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  min-height: 0 !important;
}

#outer #main .splash .module .blurb h4.heading,
#outer #main .splash .module li.blurb h4.heading,
#outer #main .splash .module .blurb .header>h4.heading {
  background-color: #fffdf2 !important;
  background-image: linear-gradient(to bottom,#a07c14 1px,#fffdf2 1px) !important;
  background-size: 100% 3px !important;
  background-position: 0 2px !important;
  background-repeat: repeat !important;
  color: #3a2a05 !important;
}

#outer #main .splash .module .blurb h4.heading a,
#outer #main .splash .module .blurb h4.heading a:link,
#outer #main .splash .module .blurb h4.heading a:visited,
#outer #main .splash .module .blurb h4.heading a[rel="author"],
#outer #main .splash .module li.blurb h4.heading a,
#outer #main .splash .module li.blurb h4.heading a:link,
#outer #main .splash .module li.blurb h4.heading a:visited,
#outer #main .splash .module li.blurb h4.heading a[rel="author"],
#outer #main .splash .module li.comment h4.heading a,
#outer #main .splash .module li.comment h4.heading a:link,
#outer #main .splash .module li.comment h4.heading a:visited {
  background-color: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  font-size: 16px !important;
  line-height: 21px !important;
  padding: 0 8px !important;
}

#outer #main .splash .module .blurb h4.heading a:hover,
#outer #main .splash .module .blurb h4.heading a:focus,
#outer #main .splash .module li.blurb h4.heading a:hover,
#outer #main .splash .module li.blurb h4.heading a:focus,
#outer #main .splash .module li.comment h4.heading a:hover,
#outer #main .splash .module li.comment h4.heading a:focus {
  background-color: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #main .splash .module li.comment h4.heading {
  background: #fffdf2 !important;
  background-image: none !important;
  color: #3a2a05 !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
}

#outer #main .splash .readings h3.heading,
#outer #main .splash .random h3.heading,
#outer #main .splash .messages h3.heading,
#outer #main .splash .latest h3.heading {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 12px !important;
}

#outer #main .splash .module h3.heading .link a,
#outer #main .splash .module h3.heading .link a:link,
#outer #main .splash .module h3.heading .link a:visited {
  background: transparent !important;
  color: #3a2a05 !important;
  font-size: 11px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  border-bottom: 1px solid #fffdf2 !important;
  padding: 0 !important;
}

#outer #main .splash .module h3.heading .link a:hover,
#outer #main .splash .module h3.heading .link a:focus {
  background: #fffdf2 !important;
  color: #3a2a05 !important;
  border-bottom: 1px solid #fffdf2 !important;
}

#outer #header {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 1240px !important;
  margin: 0 auto 14px !important;
  padding: 18px 22px 0 !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  overflow: visible !important;
}

#outer #header:after {
  content: none !important;
  display: none !important;
}

#outer #header img.logo,
#outer #header .logo,
#outer #header .heading sup,
#outer #header .heading img {
  display: none !important;
}

#outer #header .heading {
  order: 1 !important;
  display: block !important;
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  margin: 0 0 9px !important;
  padding: 0 0 9px !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 2px solid #a07c14 !important;
  text-align: left !important;
}

#outer #header .heading a {
  position: relative !important;
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 27px !important;
  font-weight: normal !important;
  letter-spacing: 0.015em !important;
  line-height: 1.15 !important;
  text-transform: none !important;
  text-decoration: none !important;
}

#outer #header .heading a:before {
  content: none !important;
  display: none !important;
  box-shadow: none !important;
}

#outer #header .heading a:hover,
#outer #header .heading a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #header .primary {
  order: 2 !important;
  display: flex !important;
  flex: 1 1 auto !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 0 9px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  list-style: none !important;
  text-align: left !important;
}

#outer #header .primary>li {
  position: relative !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #header .primary>li:not(.search)+li:not(.search) {
  margin-left: 22px !important;
}

#outer #header .primary>li:not(.search)+li:not(.search):before {
  content: "\00B7" !important;
  position: absolute !important;
  left: -13px !important;
  top: 0 !important;
  bottom: 0 !important;
  display: flex !important;
  align-items: center !important;
  padding: 0 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 11px !important;
  line-height: 1.6 !important;
}

#outer #header .primary>li>a {
  position: relative !important;
  display: inline-block !important;
  margin: 0 !important;
  padding: 1px 3px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 11px !important;
  font-weight: normal !important;
  letter-spacing: 0.13em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: nowrap !important;
}

#outer #header .primary>li>a:before,
#outer #header .primary>li:nth-child(1)>a:before,
#outer #header .primary>li:nth-child(2)>a:before,
#outer #header .primary>li:nth-child(3)>a:before,
#outer #header .primary>li:nth-child(4)>a:before,
#outer #header .primary>li:nth-child(5)>a:before,
#outer #header .primary>li:nth-child(6)>a:before {
  content: none !important;
  display: none !important;
  box-shadow: none !important;
}

#outer #header .primary>li>a:hover,
#outer #header .primary>li>a:focus,
#outer #header .primary .dropdown:hover>a,
#outer #header .primary .open>a {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #header .user,
#outer #header #greeting {
  order: 3 !important;
  display: flex !important;
  flex: 0 0 auto !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: none !important;
  margin: 0 0 0 auto !important;
  padding: 0 0 9px !important;
  background: transparent !important;
  border: none !important;
  opacity: 1 !important;
  list-style: none !important;
}

#outer #header .user>li,
#outer #header #greeting>li {
  position: relative !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #header .user>li+li,
#outer #header #greeting>li+li {
  margin-left: 22px !important;
}

#outer #header .user>li+li:before,
#outer #header #greeting>li+li:before {
  content: "\00B7" !important;
  position: absolute !important;
  left: -13px !important;
  top: 0 !important;
  bottom: 0 !important;
  display: flex !important;
  align-items: center !important;
  padding: 0 !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 11px !important;
  line-height: 1.6 !important;
}

#outer #header .user>li>a,
#outer #header #greeting>a,
#outer #header #greeting>li>a {
  position: relative !important;
  display: inline-block !important;
  margin: 0 !important;
  padding: 1px 3px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 11px !important;
  font-weight: normal !important;
  letter-spacing: 0.13em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: nowrap !important;
}

#outer #header .user>li>a:before,
#outer #header .user>li:last-child>a:before {
  content: none !important;
  display: none !important;
  box-shadow: none !important;
}

#outer #header .user>li>a:hover,
#outer #header .user>li>a:focus,
#outer #header .user .dropdown:hover>a,
#outer #header .user .open>a,
#outer #header #greeting a:hover,
#outer #header #greeting a:focus {
  background: #e0a800 !important;
  background-image: none !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  text-decoration: none !important;
}

#outer #header #greeting .icon,
#outer #header .user .icon {
  display: inline-flex !important;
  align-items: center !important;
  margin: 0 0 0 8px !important;
  padding: 0 !important;
}

#outer #header #greeting .icon img,
#outer #header .user .icon img {
  width: 17px !important;
  height: 17px !important;
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #header .primary>li.search,
#outer #header li.search {
  display: flex !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  float: none !important;
  margin: 0 34px 0 auto !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p {
  display: flex !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #header li.search legend,
#outer #header li.search label {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
}

#outer #header li.search input[type="text"],
#outer #header li.search input[type="search"],
#outer #header #site_search {
  box-sizing: border-box !important;
  width: 168px !important;
  max-width: 40vw !important;
  margin: 0 10px 0 0 !important;
  padding: 0 2px 2px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #header li.search input[type="text"]:focus,
#outer #header #site_search:focus {
  background: transparent !important;
  border: none !important;
  border-bottom: 2px solid #a07c14 !important;
  box-shadow: none !important;
  outline: none !important;
  color: #3a2a05 !important;
}

#outer #header li.search input[type="submit"] {
  appearance: none !important;
  flex: 0 0 auto !important;
  margin: 0 !important;
  padding: 1px 3px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.13em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #header li.search input[type="submit"]:hover,
#outer #header li.search input[type="submit"]:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer #header .primary>li>.menu,
#outer #header .primary>li>ul.menu {
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  margin-top: 0 !important;
}

#outer #header .user>li>.menu,
#outer #header .user>li>ul.menu,
#outer #header #greeting .menu {
  top: 100% !important;
  right: 0 !important;
  left: auto !important;
  margin-top: 0 !important;
}

#outer #header .primary>li:hover:after,
#outer #header .primary>li:focus-within:after,
#outer #header .primary>li.open:after,
#outer #header .user>li:hover:after,
#outer #header .user>li:focus-within:after,
#outer #header .user>li.open:after {
  content: "" !important;
  position: absolute !important;
  z-index: 54 !important;
  top: 100% !important;
  left: -13px !important;
  right: -13px !important;
  height: 14px !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #header .primary>li.search:hover:after,
#outer #header .primary>li.search:focus-within:after {
  content: none !important;
}

#outer #header .heading {
  position: relative !important;
  display: flex !important;
  align-items: center !important;
  min-height: 120px !important;
  padding: 0 0 9px 129px !important;
}

#outer #header .heading:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  top: 0 !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  color: #3a2a05 !important;
  box-shadow: 57px 0,58px 0,59px 0,60px 0,61px 0,54px 1px,55px 1px,56px 1px,62px 1px,63px 1px,54px 2px,63px 2px,51px 3px,52px 3px,53px 3px,64px 3px,49px 4px,50px 4px,65px 4px,46px 5px,47px 5px,48px 5px,66px 5px,67px 5px,46px 6px,67px 6px,43px 7px,44px 7px,45px 7px,68px 7px,41px 8px,42px 8px,69px 8px,38px 9px,39px 9px,40px 9px,70px 9px,71px 9px,38px 10px,71px 10px,35px 11px,36px 11px,37px 11px,72px 11px,32px 12px,33px 12px,34px 12px,73px 12px,30px 13px,31px 13px,74px 13px,75px 13px,30px 14px,75px 14px,27px 15px,28px 15px,29px 15px,76px 15px,24px 16px,25px 16px,26px 16px,74px 16px,77px 16px,78px 16px,24px 17px,75px 17px,78px 17px,23px 18px,79px 18px,20px 19px,21px 19px,22px 19px,69px 19px,79px 19px,19px 20px,20px 20px,22px 20px,66px 20px,68px 20px,79px 20px,19px 21px,21px 21px,23px 21px,67px 21px,79px 21px,18px 22px,20px 22px,22px 22px,24px 22px,64px 22px,79px 22px,16px 23px,17px 23px,19px 23px,21px 23px,23px 23px,25px 23px,61px 23px,79px 23px,15px 24px,16px 24px,18px 24px,20px 24px,22px 24px,24px 24px,26px 24px,60px 24px,76px 24px,79px 24px,15px 25px,17px 25px,19px 25px,21px 25px,23px 25px,25px 25px,27px 25px,79px 25px,15px 26px,16px 26px,18px 26px,20px 26px,22px 26px,24px 26px,26px 26px,28px 26px,56px 26px,74px 26px,78px 26px,79px 26px,15px 27px,17px 27px,19px 27px,21px 27px,23px 27px,25px 27px,27px 27px,29px 27px,53px 27px,79px 27px,15px 28px,16px 28px,18px 28px,20px 28px,22px 28px,24px 28px,26px 28px,28px 28px,30px 28px,52px 28px,68px 28px,72px 28px,73px 28px,75px 28px,76px 28px,79px 28px,15px 29px,17px 29px,19px 29px,21px 29px,23px 29px,25px 29px,27px 29px,29px 29px,31px 29px,51px 29px,73px 29px,74px 29px,75px 29px,79px 29px,15px 30px,16px 30px,18px 30px,20px 30px,22px 30px,24px 30px,26px 30px,28px 30px,30px 30px,32px 30px,48px 30px,66px 30px,70px 30px,71px 30px,72px 30px,74px 30px,78px 30px,79px 30px,15px 31px,17px 31px,19px 31px,21px 31px,23px 31px,25px 31px,27px 31px,29px 31px,31px 31px,33px 31px,45px 31px,69px 31px,70px 31px,71px 31px,72px 31px,73px 31px,75px 31px,79px 31px,15px 32px,16px 32px,18px 32px,20px 32px,22px 32px,24px 32px,26px 32px,28px 32px,30px 32px,32px 32px,34px 32px,36px 32px,42px 32px,60px 32px,64px 32px,65px 32px,66px 32px,67px 32px,69px 32px,71px 32px,72px 32px,74px 32px,76px 32px,79px 32px,15px 33px,17px 33px,19px 33px,21px 33px,23px 33px,25px 33px,27px 33px,29px 33px,31px 33px,33px 33px,35px 33px,65px 33px,66px 33px,67px 33px,68px 33px,69px 33px,70px 33px,71px 33px,72px 33px,73px 33px,75px 33px,79px 33px,15px 34px,16px 34px,18px 34px,20px 34px,22px 34px,24px 34px,26px 34px,28px 34px,30px 34px,32px 34px,34px 34px,36px 34px,40px 34px,58px 34px,62px 34px,64px 34px,66px 34px,67px 34px,68px 34px,69px 34px,70px 34px,71px 34px,72px 34px,74px 34px,78px 34px,79px 34px,15px 35px,17px 35px,19px 35px,21px 35px,23px 35px,25px 35px,27px 35px,29px 35px,31px 35px,33px 35px,35px 35px,37px 35px,38px 35px,61px 35px,62px 35px,63px 35px,64px 35px,65px 35px,66px 35px,67px 35px,68px 35px,69px 35px,70px 35px,71px 35px,72px 35px,73px 35px,75px 35px,79px 35px,15px 36px,16px 36px,18px 36px,20px 36px,22px 36px,24px 36px,26px 36px,28px 36px,30px 36px,32px 36px,34px 36px,36px 36px,40px 36px,52px 36px,56px 36px,57px 36px,58px 36px,59px 36px,61px 36px,63px 36px,64px 36px,65px 36px,66px 36px,67px 36px,68px 36px,69px 36px,70px 36px,71px 36px,72px 36px,74px 36px,76px 36px,79px 36px,15px 37px,17px 37px,19px 37px,21px 37px,23px 37px,25px 37px,27px 37px,29px 37px,31px 37px,33px 37px,35px 37px,37px 37px,38px 37px,39px 37px,57px 37px,58px 37px,59px 37px,60px 37px,61px 37px,62px 37px,63px 37px,64px 37px,65px 37px,66px 37px,67px 37px,68px 37px,69px 37px,70px 37px,71px 37px,72px 37px,73px 37px,75px 37px,79px 37px,15px 38px,16px 38px,18px 38px,20px 38px,22px 38px,24px 38px,26px 38px,28px 38px,30px 38px,32px 38px,34px 38px,36px 38px,38px 38px,40px 38px,50px 38px,54px 38px,55px 38px,56px 38px,58px 38px,59px 38px,60px 38px,61px 38px,62px 38px,64px 38px,65px 38px,66px 38px,67px 38px,68px 38px,69px 38px,70px 38px,71px 38px,72px 38px,74px 38px,78px 38px,79px 38px,15px 39px,17px 39px,19px 39px,21px 39px,23px 39px,25px 39px,27px 39px,29px 39px,31px 39px,33px 39px,35px 39px,37px 39px,38px 39px,39px 39px,41px 39px,53px 39px,54px 39px,55px 39px,56px 39px,57px 39px,58px 39px,59px 39px,60px 39px,63px 39px,65px 39px,66px 39px,67px 39px,68px 39px,69px 39px,70px 39px,71px 39px,72px 39px,73px 39px,75px 39px,79px 39px,15px 40px,16px 40px,18px 40px,20px 40px,22px 40px,24px 40px,26px 40px,28px 40px,30px 40px,32px 40px,34px 40px,36px 40px,40px 40px,42px 40px,44px 40px,48px 40px,49px 40px,50px 40px,51px 40px,53px 40px,55px 40px,56px 40px,57px 40px,58px 40px,59px 40px,61px 40px,62px 40px,63px 40px,66px 40px,67px 40px,68px 40px,69px 40px,70px 40px,71px 40px,72px 40px,74px 40px,76px 40px,79px 40px,15px 41px,17px 41px,19px 41px,21px 41px,23px 41px,25px 41px,27px 41px,29px 41px,31px 41px,33px 41px,35px 41px,37px 41px,38px 41px,39px 41px,41px 41px,43px 41px,49px 41px,50px 41px,51px 41px,52px 41px,53px 41px,54px 41px,55px 41px,56px 41px,57px 41px,58px 41px,61px 41px,62px 41px,63px 41px,66px 41px,67px 41px,68px 41px,69px 41px,70px 41px,71px 41px,72px 41px,73px 41px,75px 41px,79px 41px,15px 42px,16px 42px,18px 42px,20px 42px,22px 42px,24px 42px,26px 42px,28px 42px,30px 42px,32px 42px,34px 42px,36px 42px,38px 42px,40px 42px,42px 42px,44px 42px,46px 42px,47px 42px,48px 42px,50px 42px,51px 42px,52px 42px,53px 42px,54px 42px,55px 42px,56px 42px,57px 42px,58px 42px,60px 42px,61px 42px,62px 42px,65px 42px,66px 42px,67px 42px,68px 42px,69px 42px,70px 42px,71px 42px,72px 42px,74px 42px,78px 42px,79px 42px,15px 43px,17px 43px,19px 43px,21px 43px,23px 43px,25px 43px,27px 43px,29px 43px,31px 43px,33px 43px,35px 43px,37px 43px,38px 43px,39px 43px,41px 43px,43px 43px,47px 43px,48px 43px,49px 43px,50px 43px,51px 43px,52px 43px,53px 43px,54px 43px,55px 43px,56px 43px,57px 43px,58px 43px,60px 43px,61px 43px,62px 43px,67px 43px,68px 43px,69px 43px,70px 43px,71px 43px,72px 43px,73px 43px,75px 43px,79px 43px,15px 44px,16px 44px,18px 44px,20px 44px,22px 44px,24px 44px,26px 44px,28px 44px,30px 44px,32px 44px,34px 44px,36px 44px,40px 44px,42px 44px,44px 44px,47px 44px,48px 44px,49px 44px,50px 44px,51px 44px,52px 44px,53px 44px,58px 44px,59px 44px,65px 44px,67px 44px,68px 44px,69px 44px,70px 44px,71px 44px,72px 44px,74px 44px,76px 44px,79px 44px,15px 45px,17px 45px,19px 45px,21px 45px,23px 45px,25px 45px,27px 45px,29px 45px,31px 45px,33px 45px,35px 45px,37px 45px,38px 45px,39px 45px,41px 45px,43px 45px,47px 45px,48px 45px,49px 45px,50px 45px,51px 45px,52px 45px,53px 45px,54px 45px,55px 45px,60px 45px,64px 45px,65px 45px,67px 45px,68px 45px,69px 45px,70px 45px,71px 45px,72px 45px,73px 45px,75px 45px,79px 45px,15px 46px,16px 46px,18px 46px,20px 46px,22px 46px,24px 46px,26px 46px,28px 46px,30px 46px,32px 46px,34px 46px,36px 46px,38px 46px,40px 46px,42px 46px,44px 46px,46px 46px,47px 46px,48px 46px,49px 46px,50px 46px,51px 46px,52px 46px,53px 46px,54px 46px,55px 46px,56px 46px,57px 46px,64px 46px,68px 46px,69px 46px,70px 46px,71px 46px,72px 46px,74px 46px,78px 46px,79px 46px,15px 47px,17px 47px,19px 47px,21px 47px,23px 47px,25px 47px,27px 47px,29px 47px,31px 47px,33px 47px,35px 47px,37px 47px,38px 47px,39px 47px,41px 47px,43px 47px,47px 47px,48px 47px,49px 47px,50px 47px,51px 47px,52px 47px,53px 47px,54px 47px,55px 47px,56px 47px,57px 47px,58px 47px,64px 47px,65px 47px,66px 47px,67px 47px,68px 47px,69px 47px,70px 47px,71px 47px,72px 47px,73px 47px,75px 47px,79px 47px,15px 48px,16px 48px,18px 48px,20px 48px,22px 48px,24px 48px,26px 48px,28px 48px,30px 48px,32px 48px,34px 48px,36px 48px,40px 48px,42px 48px,44px 48px,47px 48px,48px 48px,49px 48px,50px 48px,51px 48px,52px 48px,53px 48px,54px 48px,55px 48px,56px 48px,57px 48px,59px 48px,60px 48px,61px 48px,63px 48px,64px 48px,65px 48px,67px 48px,68px 48px,69px 48px,70px 48px,71px 48px,72px 48px,74px 48px,76px 48px,79px 48px,15px 49px,17px 49px,19px 49px,21px 49px,23px 49px,25px 49px,27px 49px,29px 49px,31px 49px,33px 49px,35px 49px,37px 49px,38px 49px,39px 49px,41px 49px,43px 49px,47px 49px,48px 49px,49px 49px,50px 49px,51px 49px,52px 49px,53px 49px,54px 49px,55px 49px,56px 49px,59px 49px,60px 49px,61px 49px,62px 49px,63px 49px,64px 49px,65px 49px,66px 49px,67px 49px,68px 49px,69px 49px,70px 49px,71px 49px,72px 49px,73px 49px,75px 49px,79px 49px,15px 50px,16px 50px,18px 50px,20px 50px,22px 50px,24px 50px,26px 50px,28px 50px,30px 50px,32px 50px,34px 50px,36px 50px,38px 50px,40px 50px,42px 50px,44px 50px,46px 50px,47px 50px,48px 50px,49px 50px,50px 50px,51px 50px,52px 50px,53px 50px,54px 50px,55px 50px,57px 50px,58px 50px,59px 50px,60px 50px,61px 50px,62px 50px,63px 50px,64px 50px,65px 50px,66px 50px,68px 50px,70px 50px,71px 50px,72px 50px,74px 50px,78px 50px,79px 50px,15px 51px,17px 51px,19px 51px,21px 51px,23px 51px,25px 51px,27px 51px,29px 51px,31px 51px,33px 51px,35px 51px,37px 51px,38px 51px,39px 51px,41px 51px,43px 51px,47px 51px,48px 51px,49px 51px,50px 51px,51px 51px,52px 51px,53px 51px,57px 51px,58px 51px,59px 51px,60px 51px,61px 51px,62px 51px,63px 51px,64px 51px,65px 51px,66px 51px,67px 51px,68px 51px,69px 51px,70px 51px,71px 51px,72px 51px,79px 51px,15px 52px,16px 52px,18px 52px,20px 52px,22px 52px,24px 52px,26px 52px,28px 52px,30px 52px,32px 52px,34px 52px,36px 52px,40px 52px,42px 52px,44px 52px,47px 52px,48px 52px,49px 52px,50px 52px,51px 52px,52px 52px,55px 52px,56px 52px,57px 52px,58px 52px,59px 52px,60px 52px,61px 52px,62px 52px,63px 52px,65px 52px,67px 52px,69px 52px,70px 52px,71px 52px,72px 52px,76px 52px,79px 52px,15px 53px,17px 53px,19px 53px,21px 53px,23px 53px,25px 53px,27px 53px,29px 53px,31px 53px,33px 53px,35px 53px,37px 53px,38px 53px,39px 53px,41px 53px,43px 53px,47px 53px,48px 53px,49px 53px,50px 53px,51px 53px,52px 53px,55px 53px,56px 53px,57px 53px,58px 53px,59px 53px,60px 53px,61px 53px,62px 53px,63px 53px,64px 53px,65px 53px,66px 53px,67px 53px,68px 53px,69px 53px,79px 53px,15px 54px,16px 54px,18px 54px,20px 54px,22px 54px,24px 54px,26px 54px,28px 54px,30px 54px,32px 54px,34px 54px,36px 54px,38px 54px,40px 54px,42px 54px,44px 54px,46px 54px,47px 54px,48px 54px,49px 54px,50px 54px,51px 54px,52px 54px,53px 54px,54px 54px,55px 54px,56px 54px,57px 54px,58px 54px,60px 54px,62px 54px,64px 54px,65px 54px,66px 54px,67px 54px,74px 54px,78px 54px,79px 54px,102px 54px,103px 54px,15px 55px,17px 55px,19px 55px,21px 55px,23px 55px,25px 55px,27px 55px,29px 55px,31px 55px,33px 55px,35px 55px,37px 55px,38px 55px,39px 55px,41px 55px,43px 55px,47px 55px,48px 55px,49px 55px,50px 55px,51px 55px,52px 55px,53px 55px,54px 55px,55px 55px,56px 55px,57px 55px,58px 55px,59px 55px,60px 55px,61px 55px,62px 55px,63px 55px,64px 55px,79px 55px,102px 55px,103px 55px,104px 55px,105px 55px,106px 55px,15px 56px,16px 56px,18px 56px,20px 56px,22px 56px,24px 56px,26px 56px,28px 56px,30px 56px,32px 56px,34px 56px,36px 56px,40px 56px,42px 56px,44px 56px,47px 56px,48px 56px,49px 56px,50px 56px,51px 56px,52px 56px,53px 56px,54px 56px,55px 56px,57px 56px,59px 56px,61px 56px,62px 56px,63px 56px,64px 56px,72px 56px,76px 56px,79px 56px,102px 56px,103px 56px,104px 56px,105px 56px,106px 56px,15px 57px,17px 57px,19px 57px,21px 57px,23px 57px,25px 57px,27px 57px,29px 57px,31px 57px,33px 57px,35px 57px,37px 57px,38px 57px,39px 57px,41px 57px,43px 57px,47px 57px,48px 57px,49px 57px,50px 57px,51px 57px,52px 57px,53px 57px,54px 57px,55px 57px,56px 57px,57px 57px,58px 57px,59px 57px,60px 57px,61px 57px,79px 57px,102px 57px,103px 57px,104px 57px,105px 57px,106px 57px,15px 58px,16px 58px,18px 58px,20px 58px,22px 58px,24px 58px,26px 58px,28px 58px,30px 58px,32px 58px,34px 58px,36px 58px,38px 58px,40px 58px,42px 58px,44px 58px,46px 58px,47px 58px,48px 58px,49px 58px,50px 58px,52px 58px,54px 58px,56px 58px,57px 58px,58px 58px,59px 58px,66px 58px,70px 58px,74px 58px,78px 58px,79px 58px,100px 58px,101px 58px,102px 58px,104px 58px,105px 58px,106px 58px,107px 58px,108px 58px,109px 58px,110px 58px,15px 59px,17px 59px,19px 59px,21px 59px,23px 59px,25px 59px,27px 59px,29px 59px,31px 59px,33px 59px,35px 59px,37px 59px,38px 59px,39px 59px,41px 59px,43px 59px,47px 59px,48px 59px,49px 59px,50px 59px,51px 59px,52px 59px,53px 59px,54px 59px,55px 59px,56px 59px,79px 59px,99px 59px,100px 59px,101px 59px,102px 59px,103px 59px,104px 59px,105px 59px,106px 59px,107px 59px,108px 59px,109px 59px,110px 59px,15px 60px,16px 60px,18px 60px,20px 60px,22px 60px,24px 60px,26px 60px,28px 60px,30px 60px,32px 60px,34px 60px,36px 60px,40px 60px,42px 60px,44px 60px,47px 60px,48px 60px,49px 60px,51px 60px,53px 60px,54px 60px,55px 60px,56px 60px,64px 60px,68px 60px,72px 60px,76px 60px,79px 60px,99px 60px,101px 60px,103px 60px,104px 60px,105px 60px,106px 60px,107px 60px,109px 60px,110px 60px,14px 61px,15px 61px,17px 61px,19px 61px,21px 61px,23px 61px,25px 61px,27px 61px,29px 61px,31px 61px,33px 61px,35px 61px,37px 61px,38px 61px,39px 61px,41px 61px,43px 61px,47px 61px,48px 61px,49px 61px,50px 61px,51px 61px,52px 61px,53px 61px,79px 61px,99px 61px,100px 61px,101px 61px,102px 61px,103px 61px,104px 61px,105px 61px,106px 61px,107px 61px,108px 61px,109px 61px,110px 61px,12px 62px,13px 62px,14px 62px,16px 62px,18px 62px,20px 62px,22px 62px,24px 62px,26px 62px,28px 62px,30px 62px,32px 62px,34px 62px,36px 62px,38px 62px,40px 62px,42px 62px,44px 62px,46px 62px,47px 62px,48px 62px,49px 62px,50px 62px,58px 62px,62px 62px,66px 62px,70px 62px,73px 62px,74px 62px,75px 62px,76px 62px,78px 62px,80px 62px,81px 62px,82px 62px,83px 62px,99px 62px,100px 62px,101px 62px,102px 62px,104px 62px,106px 62px,108px 62px,109px 62px,9px 63px,10px 63px,11px 63px,13px 63px,15px 63px,17px 63px,18px 63px,19px 63px,21px 63px,23px 63px,25px 63px,27px 63px,29px 63px,31px 63px,33px 63px,35px 63px,37px 63px,38px 63px,39px 63px,41px 63px,43px 63px,70px 63px,71px 63px,72px 63px,73px 63px,81px 63px,83px 63px,84px 63px,85px 63px,86px 63px,87px 63px,99px 63px,100px 63px,101px 63px,102px 63px,103px 63px,104px 63px,105px 63px,106px 63px,107px 63px,109px 63px,9px 64px,10px 64px,12px 64px,14px 64px,16px 64px,19px 64px,20px 64px,22px 64px,24px 64px,26px 64px,28px 64px,30px 64px,32px 64px,34px 64px,36px 64px,40px 64px,42px 64px,44px 64px,56px 64px,60px 64px,64px 64px,68px 64px,70px 64px,71px 64px,72px 64px,73px 64px,76px 64px,80px 64px,81px 64px,82px 64px,83px 64px,84px 64px,85px 64px,86px 64px,87px 64px,99px 64px,100px 64px,101px 64px,102px 64px,103px 64px,104px 64px,105px 64px,106px 64px,107px 64px,109px 64px,7px 65px,8px 65px,9px 65px,11px 65px,13px 65px,15px 65px,17px 65px,18px 65px,19px 65px,21px 65px,23px 65px,25px 65px,27px 65px,29px 65px,31px 65px,33px 65px,35px 65px,37px 65px,38px 65px,39px 65px,41px 65px,43px 65px,68px 65px,69px 65px,70px 65px,71px 65px,79px 65px,88px 65px,97px 65px,98px 65px,99px 65px,100px 65px,101px 65px,102px 65px,103px 65px,104px 65px,105px 65px,106px 65px,107px 65px,110px 65px,4px 66px,5px 66px,6px 66px,8px 66px,10px 66px,12px 66px,14px 66px,16px 66px,18px 66px,20px 66px,22px 66px,24px 66px,26px 66px,28px 66px,30px 66px,32px 66px,34px 66px,36px 66px,38px 66px,40px 66px,42px 66px,44px 66px,46px 66px,50px 66px,54px 66px,58px 66px,62px 66px,66px 66px,67px 66px,68px 66px,70px 66px,74px 66px,78px 66px,79px 66px,89px 66px,90px 66px,96px 66px,98px 66px,99px 66px,100px 66px,101px 66px,102px 66px,103px 66px,104px 66px,105px 66px,106px 66px,107px 66px,108px 66px,109px 66px,110px 66px,1px 67px,2px 67px,3px 67px,5px 67px,7px 67px,9px 67px,11px 67px,13px 67px,15px 67px,17px 67px,19px 67px,21px 67px,22px 67px,23px 67px,25px 67px,27px 67px,29px 67px,31px 67px,33px 67px,35px 67px,37px 67px,38px 67px,39px 67px,41px 67px,43px 67px,78px 67px,91px 67px,96px 67px,97px 67px,99px 67px,100px 67px,101px 67px,102px 67px,103px 67px,104px 67px,105px 67px,106px 67px,107px 67px,108px 67px,109px 67px,110px 67px,1px 68px,2px 68px,4px 68px,6px 68px,8px 68px,10px 68px,12px 68px,14px 68px,16px 68px,18px 68px,20px 68px,23px 68px,24px 68px,26px 68px,28px 68px,30px 68px,32px 68px,34px 68px,36px 68px,40px 68px,42px 68px,44px 68px,48px 68px,52px 68px,56px 68px,60px 68px,64px 68px,68px 68px,72px 68px,76px 68px,77px 68px,78px 68px,91px 68px,96px 68px,98px 68px,100px 68px,101px 68px,102px 68px,103px 68px,104px 68px,105px 68px,106px 68px,107px 68px,108px 68px,109px 68px,110px 68px,0 69px,1px 69px,3px 69px,5px 69px,7px 69px,9px 69px,11px 69px,13px 69px,15px 69px,17px 69px,19px 69px,21px 69px,22px 69px,23px 69px,25px 69px,27px 69px,29px 69px,31px 69px,33px 69px,35px 69px,37px 69px,38px 69px,39px 69px,41px 69px,43px 69px,74px 69px,75px 69px,76px 69px,91px 69px,97px 69px,98px 69px,99px 69px,101px 69px,102px 69px,103px 69px,104px 69px,105px 69px,106px 69px,107px 69px,108px 69px,109px 69px,110px 69px,0 70px,2px 70px,4px 70px,6px 70px,8px 70px,10px 70px,12px 70px,14px 70px,16px 70px,18px 70px,19px 70px,20px 70px,22px 70px,24px 70px,26px 70px,28px 70px,30px 70px,32px 70px,34px 70px,36px 70px,38px 70px,40px 70px,42px 70px,44px 70px,46px 70px,50px 70px,54px 70px,58px 70px,62px 70px,66px 70px,70px 70px,72px 70px,74px 70px,76px 70px,89px 70px,90px 70px,99px 70px,100px 70px,101px 70px,102px 70px,103px 70px,104px 70px,105px 70px,106px 70px,107px 70px,0 71px,1px 71px,3px 71px,5px 71px,7px 71px,9px 71px,11px 71px,13px 71px,15px 71px,17px 71px,19px 71px,21px 71px,23px 71px,24px 71px,25px 71px,27px 71px,29px 71px,31px 71px,33px 71px,35px 71px,37px 71px,38px 71px,39px 71px,41px 71px,43px 71px,69px 71px,71px 71px,73px 71px,75px 71px,76px 71px,87px 71px,88px 71px,0 72px,2px 72px,4px 72px,6px 72px,8px 72px,10px 72px,12px 72px,14px 72px,16px 72px,18px 72px,20px 72px,22px 72px,25px 72px,26px 72px,28px 72px,30px 72px,32px 72px,34px 72px,36px 72px,40px 72px,42px 72px,44px 72px,48px 72px,52px 72px,56px 72px,60px 72px,64px 72px,68px 72px,69px 72px,70px 72px,72px 72px,73px 72px,74px 72px,76px 72px,87px 72px,88px 72px,1px 73px,2px 73px,3px 73px,5px 73px,7px 73px,9px 73px,11px 73px,13px 73px,15px 73px,17px 73px,19px 73px,21px 73px,23px 73px,25px 73px,27px 73px,29px 73px,31px 73px,33px 73px,35px 73px,37px 73px,38px 73px,39px 73px,41px 73px,43px 73px,66px 73px,67px 73px,69px 73px,71px 73px,72px 73px,73px 73px,76px 73px,84px 73px,3px 74px,4px 74px,6px 74px,8px 74px,10px 74px,12px 74px,14px 74px,16px 74px,18px 74px,20px 74px,22px 74px,24px 74px,26px 74px,28px 74px,30px 74px,32px 74px,34px 74px,36px 74px,38px 74px,40px 74px,42px 74px,44px 74px,46px 74px,50px 74px,54px 74px,58px 74px,62px 74px,64px 74px,66px 74px,68px 74px,70px 74px,72px 74px,74px 74px,75px 74px,83px 74px,3px 75px,5px 75px,7px 75px,9px 75px,11px 75px,13px 75px,15px 75px,17px 75px,19px 75px,21px 75px,23px 75px,25px 75px,27px 75px,29px 75px,31px 75px,33px 75px,35px 75px,37px 75px,38px 75px,39px 75px,41px 75px,43px 75px,64px 75px,65px 75px,67px 75px,72px 75px,73px 75px,74px 75px,75px 75px,83px 75px,4px 76px,6px 76px,8px 76px,10px 76px,12px 76px,14px 76px,16px 76px,18px 76px,20px 76px,22px 76px,24px 76px,26px 76px,28px 76px,30px 76px,32px 76px,34px 76px,36px 76px,40px 76px,42px 76px,44px 76px,48px 76px,52px 76px,56px 76px,60px 76px,61px 76px,62px 76px,64px 76px,68px 76px,70px 76px,71px 76px,72px 76px,83px 76px,84px 76px,85px 76px,86px 76px,5px 77px,6px 77px,7px 77px,9px 77px,11px 77px,13px 77px,15px 77px,17px 77px,19px 77px,21px 77px,23px 77px,25px 77px,27px 77px,29px 77px,31px 77px,33px 77px,35px 77px,37px 77px,38px 77px,39px 77px,41px 77px,43px 77px,58px 77px,59px 77px,61px 77px,63px 77px,69px 77px,72px 77px,84px 77px,85px 77px,86px 77px,7px 78px,8px 78px,10px 78px,12px 78px,14px 78px,16px 78px,18px 78px,20px 78px,22px 78px,24px 78px,26px 78px,28px 78px,30px 78px,32px 78px,34px 78px,36px 78px,38px 78px,40px 78px,42px 78px,44px 78px,46px 78px,50px 78px,54px 78px,55px 78px,56px 78px,57px 78px,58px 78px,60px 78px,62px 78px,66px 78px,67px 78px,68px 78px,87px 78px,88px 78px,97px 78px,98px 78px,7px 79px,9px 79px,11px 79px,13px 79px,15px 79px,17px 79px,19px 79px,21px 79px,23px 79px,25px 79px,27px 79px,29px 79px,31px 79px,33px 79px,35px 79px,37px 79px,38px 79px,39px 79px,41px 79px,43px 79px,55px 79px,56px 79px,57px 79px,59px 79px,65px 79px,66px 79px,67px 79px,68px 79px,87px 79px,88px 79px,97px 79px,98px 79px,8px 80px,10px 80px,12px 80px,14px 80px,16px 80px,18px 80px,20px 80px,22px 80px,24px 80px,26px 80px,28px 80px,30px 80px,32px 80px,34px 80px,36px 80px,37px 80px,38px 80px,40px 80px,42px 80px,44px 80px,48px 80px,52px 80px,53px 80px,54px 80px,56px 80px,60px 80px,62px 80px,63px 80px,64px 80px,72px 80px,88px 80px,96px 80px,97px 80px,99px 80px,100px 80px,101px 80px,102px 80px,9px 81px,10px 81px,11px 81px,13px 81px,15px 81px,17px 81px,19px 81px,21px 81px,23px 81px,25px 81px,27px 81px,29px 81px,31px 81px,33px 81px,35px 81px,36px 81px,37px 81px,38px 81px,39px 81px,41px 81px,43px 81px,50px 81px,51px 81px,53px 81px,60px 81px,61px 81px,69px 81px,70px 81px,71px 81px,72px 81px,88px 81px,95px 81px,96px 81px,97px 81px,98px 81px,99px 81px,103px 81px,104px 81px,105px 81px,11px 82px,12px 82px,14px 82px,16px 82px,18px 82px,20px 82px,22px 82px,24px 82px,26px 82px,28px 82px,30px 82px,32px 82px,34px 82px,36px 82px,38px 82px,40px 82px,42px 82px,44px 82px,46px 82px,47px 82px,48px 82px,50px 82px,52px 82px,54px 82px,58px 82px,59px 82px,66px 82px,67px 82px,68px 82px,69px 82px,89px 82px,90px 82px,91px 82px,93px 82px,94px 82px,95px 82px,96px 82px,98px 82px,99px 82px,104px 82px,106px 82px,107px 82px,11px 83px,13px 83px,15px 83px,17px 83px,19px 83px,21px 83px,23px 83px,25px 83px,27px 83px,29px 83px,31px 83px,33px 83px,35px 83px,36px 83px,37px 83px,39px 83px,41px 83px,43px 83px,47px 83px,48px 83px,49px 83px,51px 83px,57px 83px,58px 83px,59px 83px,66px 83px,67px 83px,68px 83px,69px 83px,89px 83px,90px 83px,91px 83px,93px 83px,95px 83px,96px 83px,97px 83px,98px 83px,99px 83px,105px 83px,107px 83px,12px 84px,13px 84px,14px 84px,16px 84px,18px 84px,20px 84px,22px 84px,24px 84px,26px 84px,28px 84px,30px 84px,32px 84px,34px 84px,35px 84px,38px 84px,40px 84px,42px 84px,44px 84px,45px 84px,46px 84px,48px 84px,52px 84px,54px 84px,55px 84px,56px 84px,65px 84px,66px 84px,67px 84px,68px 84px,91px 84px,92px 84px,95px 84px,96px 84px,97px 84px,98px 84px,108px 84px,109px 84px,14px 85px,15px 85px,17px 85px,19px 85px,21px 85px,23px 85px,25px 85px,27px 85px,29px 85px,31px 85px,33px 85px,35px 85px,36px 85px,37px 85px,39px 85px,41px 85px,42px 85px,43px 85px,45px 85px,51px 85px,52px 85px,53px 85px,64px 85px,65px 85px,74px 85px,75px 85px,76px 85px,77px 85px,78px 85px,91px 85px,93px 85px,109px 85px,15px 86px,16px 86px,18px 86px,20px 86px,22px 86px,24px 86px,26px 86px,28px 86px,30px 86px,32px 86px,34px 86px,35px 86px,36px 86px,38px 86px,40px 86px,42px 86px,44px 86px,46px 86px,50px 86px,64px 86px,72px 86px,73px 86px,79px 86px,91px 86px,92px 86px,94px 86px,96px 86px,100px 86px,109px 86px,15px 87px,17px 87px,19px 87px,21px 87px,23px 87px,25px 87px,27px 87px,29px 87px,31px 87px,33px 87px,35px 87px,36px 87px,37px 87px,39px 87px,41px 87px,43px 87px,49px 87px,50px 87px,64px 87px,72px 87px,79px 87px,91px 87px,93px 87px,95px 87px,101px 87px,109px 87px,16px 88px,17px 88px,18px 88px,20px 88px,22px 88px,24px 88px,26px 88px,28px 88px,30px 88px,32px 88px,34px 88px,36px 88px,38px 88px,40px 88px,44px 88px,47px 88px,48px 88px,65px 88px,69px 88px,70px 88px,71px 88px,80px 88px,91px 88px,92px 88px,93px 88px,94px 88px,96px 88px,98px 88px,107px 88px,108px 88px,109px 88px,18px 89px,19px 89px,20px 89px,21px 89px,22px 89px,23px 89px,24px 89px,25px 89px,27px 89px,29px 89px,31px 89px,33px 89px,35px 89px,37px 89px,39px 89px,43px 89px,44px 89px,45px 89px,46px 89px,65px 89px,66px 89px,67px 89px,68px 89px,73px 89px,74px 89px,75px 89px,81px 89px,82px 89px,91px 89px,93px 89px,95px 89px,97px 89px,99px 89px,101px 89px,106px 89px,26px 90px,28px 90px,30px 90px,32px 90px,34px 90px,36px 90px,38px 90px,39px 90px,40px 90px,41px 90px,42px 90px,64px 90px,70px 90px,72px 90px,74px 90px,75px 90px,76px 90px,78px 90px,83px 90px,92px 90px,94px 90px,96px 90px,97px 90px,98px 90px,99px 90px,100px 90px,102px 90px,106px 90px,26px 91px,27px 91px,28px 91px,29px 91px,30px 91px,31px 91px,32px 91px,33px 91px,34px 91px,35px 91px,36px 91px,37px 91px,38px 91px,39px 91px,40px 91px,41px 91px,42px 91px,64px 91px,70px 91px,71px 91px,72px 91px,73px 91px,74px 91px,75px 91px,76px 91px,77px 91px,78px 91px,79px 91px,83px 91px,92px 91px,93px 91px,94px 91px,95px 91px,97px 91px,98px 91px,99px 91px,101px 91px,103px 91px,104px 91px,105px 91px,106px 91px,61px 92px,62px 92px,63px 92px,69px 92px,71px 92px,73px 92px,75px 92px,77px 92px,79px 92px,84px 92px,95px 92px,96px 92px,97px 92px,98px 92px,99px 92px,100px 92px,101px 92px,102px 92px,103px 92px,58px 93px,59px 93px,60px 93px,65px 93px,66px 93px,67px 93px,68px 93px,69px 93px,70px 93px,71px 93px,72px 93px,73px 93px,74px 93px,75px 93px,76px 93px,77px 93px,78px 93px,79px 93px,80px 93px,81px 93px,82px 93px,85px 93px,86px 93px,55px 94px,56px 94px,57px 94px,62px 94px,64px 94px,66px 94px,68px 94px,70px 94px,71px 94px,72px 94px,74px 94px,75px 94px,76px 94px,78px 94px,80px 94px,82px 94px,87px 94px,55px 95px,62px 95px,63px 95px,64px 95px,65px 95px,66px 95px,67px 95px,68px 95px,69px 95px,70px 95px,71px 95px,72px 95px,73px 95px,74px 95px,75px 95px,76px 95px,77px 95px,78px 95px,79px 95px,80px 95px,81px 95px,82px 95px,87px 95px,53px 96px,54px 96px,61px 96px,63px 96px,65px 96px,67px 96px,69px 96px,71px 96px,72px 96px,73px 96px,75px 96px,77px 96px,79px 96px,80px 96px,81px 96px,82px 96px,83px 96px,88px 96px,50px 97px,51px 97px,52px 97px,57px 97px,58px 97px,59px 97px,60px 97px,61px 97px,62px 97px,63px 97px,64px 97px,65px 97px,66px 97px,67px 97px,68px 97px,69px 97px,70px 97px,71px 97px,72px 97px,73px 97px,74px 97px,75px 97px,76px 97px,77px 97px,78px 97px,79px 97px,80px 97px,81px 97px,82px 97px,83px 97px,89px 97px,90px 97px,47px 98px,48px 98px,49px 98px,54px 98px,55px 98px,56px 98px,58px 98px,60px 98px,62px 98px,64px 98px,66px 98px,67px 98px,68px 98px,70px 98px,72px 98px,73px 98px,74px 98px,75px 98px,76px 98px,78px 98px,79px 98px,80px 98px,81px 98px,82px 98px,83px 98px,91px 98px,47px 99px,54px 99px,55px 99px,56px 99px,57px 99px,58px 99px,59px 99px,60px 99px,61px 99px,62px 99px,63px 99px,64px 99px,65px 99px,66px 99px,67px 99px,68px 99px,69px 99px,70px 99px,71px 99px,72px 99px,73px 99px,74px 99px,75px 99px,76px 99px,77px 99px,78px 99px,79px 99px,80px 99px,81px 99px,82px 99px,83px 99px,91px 99px,45px 100px,46px 100px,51px 100px,53px 100px,55px 100px,57px 100px,58px 100px,59px 100px,61px 100px,63px 100px,64px 100px,65px 100px,67px 100px,69px 100px,71px 100px,73px 100px,75px 100px,77px 100px,79px 100px,80px 100px,81px 100px,82px 100px,91px 100px,41px 101px,42px 101px,43px 101px,44px 101px,49px 101px,50px 101px,51px 101px,52px 101px,53px 101px,54px 101px,55px 101px,56px 101px,57px 101px,58px 101px,59px 101px,60px 101px,61px 101px,62px 101px,63px 101px,64px 101px,65px 101px,66px 101px,67px 101px,68px 101px,69px 101px,70px 101px,71px 101px,72px 101px,73px 101px,74px 101px,75px 101px,76px 101px,77px 101px,78px 101px,79px 101px,91px 101px,38px 102px,39px 102px,40px 102px,49px 102px,50px 102px,52px 102px,54px 102px,56px 102px,58px 102px,60px 102px,61px 102px,62px 102px,64px 102px,65px 102px,66px 102px,67px 102px,68px 102px,70px 102px,72px 102px,73px 102px,74px 102px,75px 102px,76px 102px,86px 102px,90px 102px,91px 102px,38px 103px,39px 103px,41px 103px,49px 103px,50px 103px,51px 103px,52px 103px,53px 103px,54px 103px,55px 103px,56px 103px,57px 103px,58px 103px,59px 103px,60px 103px,61px 103px,62px 103px,63px 103px,64px 103px,65px 103px,66px 103px,67px 103px,68px 103px,69px 103px,70px 103px,71px 103px,72px 103px,73px 103px,74px 103px,75px 103px,76px 103px,89px 103px,90px 103px,91px 103px,38px 104px,40px 104px,42px 104px,50px 104px,51px 104px,52px 104px,53px 104px,55px 104px,57px 104px,59px 104px,61px 104px,62px 104px,63px 104px,64px 104px,65px 104px,66px 104px,67px 104px,69px 104px,70px 104px,71px 104px,72px 104px,73px 104px,84px 104px,87px 104px,88px 104px,38px 105px,39px 105px,41px 105px,43px 105px,51px 105px,52px 105px,53px 105px,54px 105px,55px 105px,56px 105px,57px 105px,58px 105px,59px 105px,60px 105px,61px 105px,62px 105px,63px 105px,64px 105px,65px 105px,66px 105px,67px 105px,68px 105px,69px 105px,70px 105px,71px 105px,85px 105px,86px 105px,38px 106px,40px 106px,42px 106px,44px 106px,51px 106px,52px 106px,54px 106px,55px 106px,56px 106px,58px 106px,60px 106px,61px 106px,62px 106px,64px 106px,66px 106px,68px 106px,69px 106px,70px 106px,71px 106px,82px 106px,84px 106px,85px 106px,86px 106px,39px 107px,40px 107px,41px 107px,42px 107px,43px 107px,45px 107px,53px 107px,54px 107px,55px 107px,56px 107px,57px 107px,58px 107px,59px 107px,60px 107px,61px 107px,62px 107px,63px 107px,64px 107px,65px 107px,66px 107px,67px 107px,68px 107px,81px 107px,82px 107px,83px 107px,41px 108px,42px 108px,43px 108px,44px 108px,46px 108px,54px 108px,55px 108px,56px 108px,57px 108px,59px 108px,61px 108px,62px 108px,63px 108px,64px 108px,65px 108px,76px 108px,79px 108px,80px 108px,42px 109px,43px 109px,45px 109px,47px 109px,55px 109px,56px 109px,57px 109px,58px 109px,59px 109px,60px 109px,61px 109px,62px 109px,63px 109px,77px 109px,78px 109px,42px 110px,44px 110px,45px 110px,46px 110px,48px 110px,55px 110px,56px 110px,57px 110px,58px 110px,59px 110px,60px 110px,61px 110px,62px 110px,63px 110px,74px 110px,76px 110px,77px 110px,78px 110px,43px 111px,44px 111px,45px 111px,46px 111px,47px 111px,49px 111px,58px 111px,59px 111px,60px 111px,73px 111px,74px 111px,75px 111px,45px 112px,46px 112px,47px 112px,48px 112px,50px 112px,68px 112px,70px 112px,71px 112px,72px 112px,46px 113px,47px 113px,49px 113px,51px 113px,69px 113px,46px 114px,48px 114px,49px 114px,50px 114px,52px 114px,66px 114px,68px 114px,69px 114px,47px 115px,48px 115px,49px 115px,50px 115px,51px 115px,53px 115px,65px 115px,66px 115px,67px 115px,49px 116px,50px 116px,51px 116px,52px 116px,54px 116px,60px 116px,62px 116px,63px 116px,64px 116px,50px 117px,51px 117px,53px 117px,61px 117px,50px 118px,52px 118px,53px 118px,54px 118px,58px 118px,60px 118px,61px 118px,51px 119px,52px 119px,53px 119px,54px 119px,55px 119px,56px 119px,57px 119px,58px 119px,59px 119px !important;
}

#outer #main li.blurb>.header>.icon,
#outer #main li.blurb>.header>div.icon,
#outer #main li.blurb>.header>p.icon {
  order: 3 !important;
  position: static !important;
  float: none !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  bottom: auto !important;
  flex: 0 0 auto !important;
  align-self: flex-start !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  margin: 12px 14px 2px 18px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  overflow: visible !important;
  text-align: left !important;
}

#outer #main li.blurb>.header>.icon a {
  display: block !important;
  position: static !important;
  float: none !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  bottom: auto !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main li.blurb>.header>.icon img {
  display: block !important;
  position: static !important;
  float: none !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 72px !important;
  max-height: 72px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  filter: grayscale(100%) contrast(68%) brightness(100%) sepia(100%) hue-rotate(5deg) saturate(147%) !important;
}

#outer #main li.blurb>.header>h5.heading:not(.fandoms) {
  order: 4 !important;
  flex: 1 1 140px !important;
  align-self: center !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  margin: 12px 18px 2px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  text-align: left !important;
}

#outer #main #leave_filters,
#outer #main .filters .close,
#outer #main #work-filters .close,
#outer #main #bookmark-filters .close {
  position: static !important;
  float: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: 100% !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  z-index: auto !important;
  overflow: visible !important;
  margin: 0 0 10px !important;
}

#outer #main .actions a.hidden.bookmark_form_placement_close:not([style]),
#outer #main .actions a.hidden.bookmark_form_placement_close[style*="display: none"],
#outer #main .actions a.hidden.bookmark_form_placement_close[style*="display:none"] {
  display: none !important;
}

#outer #main ul.work.navigation.actions li.chapter.previous>a,
#outer #main ul.work.navigation.actions li.chapter.next>a {
  padding-left: 16px !important;
  padding-right: 16px !important;
}

#outer #main ul.work.navigation.actions li.edit>a:before {
  box-shadow: 5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,5px 2px,6px 2px,7px 2px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,5px 5px,6px 5px,11px 5px,12px 5px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,5px 7px,6px 7px,11px 7px,12px 7px,5px 8px,6px 8px,11px 8px,12px 8px,5px 9px,6px 9px,11px 9px,12px 9px,5px 10px,6px 10px,11px 10px,12px 10px,5px 11px,6px 11px,11px 11px,12px 11px,5px 12px,6px 12px,11px 12px,12px 12px,6px 13px,11px 13px,7px 14px,8px 14px,9px 14px,10px 14px,8px 15px,9px 15px,8px 16px,9px 16px !important;
}

#outer #main ul.work.navigation.actions li.edit.tag>a:before {
  box-shadow: 10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,9px 2px,16px 2px,8px 3px,16px 3px,7px 4px,16px 4px,6px 5px,16px 5px,7px 6px,16px 6px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,16px 7px,4px 8px,5px 8px,13px 8px,16px 8px,3px 9px,4px 9px,13px 9px,15px 9px,16px 9px,2px 10px,3px 10px,5px 10px,6px 10px,7px 10px,8px 10px,13px 10px,1px 11px,5px 11px,8px 11px,13px 11px,2px 12px,5px 12px,6px 12px,7px 12px,8px 12px,13px 12px,3px 13px,13px 13px,4px 14px,13px 14px,5px 15px,13px 15px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px !important;
}

#outer #main .splash .favorite.module h3.heading,
#outer #main .splash .browse.module h3.heading,
#outer #main .splash .messages.module h3.heading,
#outer #main .splash .readings.module h3.heading {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 12px !important;
  box-sizing: border-box !important;
  min-height: 46px !important;
  padding: 8px 16px 8px 58px !important;
}

#outer #main .splash .messages.module h3.heading .title,
#outer #main .splash .readings.module h3.heading .title {
  flex: 1 1 auto !important;
  min-width: 0 !important;
}

#outer #main .splash .messages.module h3.heading .link,
#outer #main .splash .readings.module h3.heading .link {
  flex: 0 0 auto !important;
}

#outer #main .splash .favorite.module h3.heading:before,
#outer #main .splash .browse.module h3.heading:before,
#outer #main .splash .messages.module h3.heading:before,
#outer #main .splash .readings.module h3.heading:before {
  content: "" !important;
  position: absolute !important;
  left: 16px !important;
  top: 50% !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  padding: 0 !important;
  margin: -15px 0 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
}

#outer #main .splash .favorite.module h3.heading:before,
#outer #main .splash .browse.module h3.heading:before {
  box-shadow: 10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,8px 2px,9px 2px,10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,6px 3px,7px 3px,8px 3px,18px 3px,19px 3px,20px 3px,5px 4px,6px 4px,7px 4px,19px 4px,20px 4px,21px 4px,4px 5px,5px 5px,21px 5px,22px 5px,4px 6px,13px 6px,22px 6px,3px 7px,4px 7px,13px 7px,22px 7px,23px 7px,2px 8px,3px 8px,13px 8px,23px 8px,24px 8px,2px 9px,3px 9px,12px 9px,13px 9px,14px 9px,23px 9px,24px 9px,2px 10px,12px 10px,13px 10px,14px 10px,24px 10px,2px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px,15px 11px,16px 11px,17px 11px,18px 11px,24px 11px,2px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,16px 12px,17px 12px,24px 12px,2px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,24px 13px,2px 14px,11px 14px,12px 14px,13px 14px,14px 14px,15px 14px,24px 14px,2px 15px,10px 15px,11px 15px,12px 15px,13px 15px,14px 15px,15px 15px,16px 15px,24px 15px,2px 16px,3px 16px,10px 16px,11px 16px,15px 16px,16px 16px,23px 16px,24px 16px,2px 17px,3px 17px,10px 17px,16px 17px,23px 17px,24px 17px,3px 18px,4px 18px,20px 18px,21px 18px,22px 18px,23px 18px,4px 19px,19px 19px,20px 19px,21px 19px,22px 19px,4px 20px,5px 20px,19px 20px,20px 20px,21px 20px,22px 20px,23px 20px,5px 21px,6px 21px,7px 21px,19px 21px,20px 21px,23px 21px,24px 21px,6px 22px,7px 22px,8px 22px,18px 22px,19px 22px,20px 22px,21px 22px,24px 22px,25px 22px,8px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,15px 23px,16px 23px,17px 23px,18px 23px,21px 23px,22px 23px,25px 23px,26px 23px,10px 24px,11px 24px,12px 24px,13px 24px,14px 24px,15px 24px,16px 24px,22px 24px,23px 24px,26px 24px,27px 24px,23px 25px,24px 25px,27px 25px,28px 25px,24px 26px,25px 26px,28px 26px,29px 26px,25px 27px,26px 27px,29px 27px,30px 27px,26px 28px,27px 28px,28px 28px,29px 28px,30px 28px,27px 29px,28px 29px,29px 29px,30px 29px,28px 30px,29px 30px !important;
}

#outer #main .splash .messages.module h3.heading:before {
  box-shadow: 10px 2px,11px 2px,12px 2px,13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,8px 3px,9px 3px,10px 3px,11px 3px,17px 3px,18px 3px,19px 3px,20px 3px,7px 4px,8px 4px,20px 4px,21px 4px,6px 5px,7px 5px,21px 5px,22px 5px,26px 5px,27px 5px,28px 5px,29px 5px,30px 5px,5px 6px,6px 6px,22px 6px,23px 6px,26px 6px,30px 6px,4px 7px,5px 7px,23px 7px,24px 7px,26px 7px,30px 7px,4px 8px,24px 8px,26px 8px,30px 8px,3px 9px,4px 9px,24px 9px,25px 9px,26px 9px,30px 9px,3px 10px,4px 10px,24px 10px,25px 10px,26px 10px,27px 10px,28px 10px,29px 10px,30px 10px,3px 11px,25px 11px,26px 11px,27px 11px,3px 12px,25px 12px,26px 12px,27px 12px,3px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,10px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px,16px 13px,17px 13px,18px 13px,19px 13px,20px 13px,21px 13px,22px 13px,23px 13px,24px 13px,25px 13px,26px 13px,27px 13px,3px 14px,4px 14px,24px 14px,25px 14px,26px 14px,27px 14px,3px 15px,4px 15px,24px 15px,25px 15px,26px 15px,27px 15px,3px 16px,4px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px,24px 16px,25px 16px,26px 16px,27px 16px,3px 17px,4px 17px,7px 17px,8px 17px,9px 17px,10px 17px,11px 17px,12px 17px,13px 17px,14px 17px,15px 17px,16px 17px,24px 17px,25px 17px,26px 17px,27px 17px,3px 18px,4px 18px,24px 18px,25px 18px,3px 19px,4px 19px,7px 19px,8px 19px,9px 19px,10px 19px,11px 19px,12px 19px,13px 19px,14px 19px,24px 19px,25px 19px,3px 20px,4px 20px,7px 20px,8px 20px,9px 20px,10px 20px,11px 20px,12px 20px,13px 20px,14px 20px,24px 20px,25px 20px,3px 21px,4px 21px,24px 21px,25px 21px,3px 22px,4px 22px,24px 22px,25px 22px,3px 23px,4px 23px,5px 23px,6px 23px,7px 23px,8px 23px,9px 23px,10px 23px,11px 23px,12px 23px,13px 23px,14px 23px,15px 23px,16px 23px,17px 23px,18px 23px,19px 23px,20px 23px,21px 23px,22px 23px,23px 23px,24px 23px,25px 23px,12px 24px,13px 24px,14px 24px,15px 24px,16px 24px,12px 25px,13px 25px,14px 25px,15px 25px,16px 25px,12px 26px,13px 26px,14px 26px,15px 26px,16px 26px,12px 27px,13px 27px,14px 27px,15px 27px,16px 27px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,12px 29px,13px 29px,14px 29px,15px 29px,16px 29px,12px 30px,13px 30px,14px 30px,15px 30px,16px 30px !important;
}

#outer #main .splash .readings.module h3.heading:before {
  box-shadow: 13px 2px,14px 2px,15px 2px,16px 2px,17px 2px,18px 2px,13px 3px,14px 3px,15px 3px,16px 3px,17px 3px,18px 3px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,13px 4px,14px 4px,15px 4px,16px 4px,17px 4px,18px 4px,23px 4px,24px 4px,25px 4px,26px 4px,27px 4px,28px 4px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,13px 5px,14px 5px,15px 5px,16px 5px,17px 5px,18px 5px,22px 5px,23px 5px,24px 5px,25px 5px,26px 5px,27px 5px,28px 5px,2px 6px,3px 6px,8px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,15px 6px,16px 6px,17px 6px,18px 6px,19px 6px,20px 6px,21px 6px,23px 6px,28px 6px,29px 6px,2px 7px,3px 7px,9px 7px,10px 7px,21px 7px,22px 7px,28px 7px,29px 7px,2px 8px,3px 8px,7px 8px,8px 8px,9px 8px,22px 8px,23px 8px,24px 8px,28px 8px,29px 8px,3px 9px,4px 9px,5px 9px,7px 9px,15px 9px,16px 9px,24px 9px,26px 9px,27px 9px,28px 9px,3px 10px,4px 10px,6px 10px,7px 10px,15px 10px,16px 10px,24px 10px,25px 10px,27px 10px,28px 10px,5px 11px,6px 11px,15px 11px,16px 11px,25px 11px,26px 11px,5px 12px,15px 12px,16px 12px,26px 12px,4px 13px,5px 13px,15px 13px,16px 13px,26px 13px,27px 13px,4px 14px,15px 14px,16px 14px,27px 14px,4px 15px,15px 15px,16px 15px,27px 15px,4px 16px,15px 16px,16px 16px,27px 16px,4px 17px,15px 17px,16px 17px,27px 17px,4px 18px,15px 18px,16px 18px,17px 18px,18px 18px,27px 18px,4px 19px,18px 19px,19px 19px,27px 19px,4px 20px,20px 20px,21px 20px,27px 20px,4px 21px,5px 21px,21px 21px,26px 21px,27px 21px,5px 22px,26px 22px,5px 23px,6px 23px,25px 23px,26px 23px,6px 24px,7px 24px,24px 24px,25px 24px,5px 25px,6px 25px,7px 25px,24px 25px,25px 25px,26px 25px,4px 26px,5px 26px,6px 26px,7px 26px,8px 26px,9px 26px,22px 26px,23px 26px,24px 26px,25px 26px,26px 26px,27px 26px,3px 27px,4px 27px,5px 27px,9px 27px,10px 27px,21px 27px,22px 27px,26px 27px,27px 27px,28px 27px,2px 28px,3px 28px,4px 28px,10px 28px,11px 28px,12px 28px,13px 28px,14px 28px,15px 28px,16px 28px,17px 28px,18px 28px,19px 28px,20px 28px,21px 28px,27px 28px,28px 28px,29px 28px,3px 29px,13px 29px,14px 29px,15px 29px,16px 29px,17px 29px,18px 29px,28px 29px !important;
}

#outer #dashboard h4.landmark.heading,
#outer #dashboard .landmark.heading {
  float: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  overflow: visible !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dd.required,
#outer #main .required label,
#outer #main dt.required label,
#outer #main dd.required label,
#outer #main .required .warnings,
#outer #main p.required.notice {
  color: #3a2a05 !important;
}

#outer #main input[type="file"] {
  box-sizing: border-box !important;
  display: block !important;
  width: auto !important;
  max-width: 100% !important;
  min-height: 0 !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 0 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
  color: #3a2a05 !important;
  font-family: Geneva,Verdana,"Lucida Grande",sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.02em !important;
  padding: 7px 10px !important;
  cursor: pointer;
}

#outer #main input[type="file"]::file-selector-button {
  appearance: none !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  padding: 3px 14px !important;
  margin: 0 12px 0 0 !important;
  cursor: pointer;
}

#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  background: #fffdf2 !important;
  background-image: none !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  color: #3a2a05 !important;
  font-family: Chicago,ChicagoFLF,Krungthep,Charcoal,Geneva,Verdana,sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.02em !important;
  padding: 3px 14px !important;
  margin: 0 12px 0 0 !important;
  cursor: pointer;
}

#outer #main input[type="file"]::file-selector-button:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer img[src*="images/lock"],
#outer img[title="Restricted"],
#outer img[alt="(Restricted)"] {
  filter: brightness(0) invert(6.4%) sepia(93.1%) saturate(355.7%) hue-rotate(4deg) brightness(232.5%) contrast(103.9%) !important;
}

#outer #main ul.navigation.actions li form[action*="subscriptions"] {
  position: relative !important;
  display: inline-block !important;
  vertical-align: top !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
}

#outer #main ul.navigation.actions li form[action*="subscriptions"] input[type="submit"],
#outer #main form[action*="subscriptions"] input[type="submit"] {
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  appearance: none !important;
  box-sizing: border-box !important;
  height: 28px !important;
  min-height: 28px !important;
  max-height: 28px !important;
  line-height: 26px !important;
  vertical-align: top !important;
  margin: 0 !important;
  padding: 0 16px 0 30px !important;
  border: 1px solid #a07c14 !important;
  border-radius: 7px !important;
}

#outer #main ul.navigation.actions li form[action*="subscriptions"]:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  z-index: 2 !important;
  box-shadow: 2px 3px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,2px 4px,3px 4px,13px 4px,14px 4px,2px 5px,4px 5px,5px 5px,11px 5px,12px 5px,15px 5px,2px 6px,6px 6px,7px 6px,9px 6px,10px 6px,15px 6px,2px 7px,8px 7px,15px 7px,2px 8px,15px 8px,2px 9px,15px 9px,2px 10px,15px 10px,2px 11px,15px 11px,2px 12px,15px 12px,2px 13px,3px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,10px 13px,11px 13px,12px 13px,13px 13px,14px 13px,15px 13px !important;
}

#outer #main ul.navigation.actions li form[action*="subscriptions"]:hover:before {
  color: #3a2a05 !important;
}

#outer #main ul.navigation.actions li a[href$="/works/show_multiple"],
#outer #dashboard ul.navigation.actions li a[href$="/works/show_multiple"],
#outer #main ul.navigation.actions li a[href$="/invitations"],
#outer #dashboard ul.navigation.actions li a[href$="/invitations"] {
  position: relative !important;
  padding-left: 30px !important;
}

#outer #main ul.navigation.actions li a[href$="/works/show_multiple"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/works/show_multiple"]:before,
#outer #main ul.navigation.actions li a[href$="/invitations"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/invitations"]:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  z-index: 2 !important;
}

#outer #main ul.navigation.actions li a[href$="/works/show_multiple"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/works/show_multiple"]:before {
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,1px 2px,7px 2px,10px 2px,16px 2px,1px 3px,3px 3px,4px 3px,5px 3px,7px 3px,10px 3px,12px 3px,13px 3px,14px 3px,16px 3px,1px 4px,7px 4px,10px 4px,16px 4px,1px 5px,3px 5px,4px 5px,5px 5px,7px 5px,10px 5px,12px 5px,13px 5px,14px 5px,16px 5px,1px 6px,7px 6px,10px 6px,16px 6px,1px 7px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,1px 10px,2px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,10px 10px,11px 10px,12px 10px,13px 10px,14px 10px,15px 10px,16px 10px,1px 11px,7px 11px,10px 11px,16px 11px,1px 12px,3px 12px,4px 12px,5px 12px,7px 12px,10px 12px,12px 12px,13px 12px,14px 12px,16px 12px,1px 13px,7px 13px,10px 13px,16px 13px,1px 14px,3px 14px,4px 14px,5px 14px,7px 14px,10px 14px,12px 14px,13px 14px,14px 14px,16px 14px,1px 15px,7px 15px,10px 15px,16px 15px,1px 16px,2px 16px,3px 16px,4px 16px,5px 16px,6px 16px,7px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px !important;
}

#outer #main ul.navigation.actions li a[href$="/invitations"]:before,
#outer #dashboard ul.navigation.actions li a[href$="/invitations"]:before {
  box-shadow: 10px 2px,11px 2px,12px 2px,9px 3px,13px 3px,1px 4px,2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,13px 4px,14px 4px,15px 4px,16px 4px,1px 5px,9px 5px,11px 5px,13px 5px,16px 5px,1px 6px,10px 6px,11px 6px,12px 6px,16px 6px,1px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,11px 7px,16px 7px,1px 8px,16px 8px,1px 9px,11px 9px,16px 9px,1px 10px,3px 10px,4px 10px,5px 10px,6px 10px,7px 10px,8px 10px,16px 10px,1px 11px,10px 11px,11px 11px,12px 11px,16px 11px,1px 12px,9px 12px,13px 12px,16px 12px,1px 13px,2px 13px,3px 13px,4px 13px,5px 13px,6px 13px,7px 13px,8px 13px,9px 13px,13px 13px,14px 13px,15px 13px,16px 13px,9px 14px,13px 14px,10px 15px,11px 15px,12px 15px !important;
}

#outer #main ul.navigation.actions li a[href$="/works/show_multiple"]:hover:before,
#outer #dashboard ul.navigation.actions li a[href$="/works/show_multiple"]:hover:before,
#outer #main ul.navigation.actions li a[href$="/invitations"]:hover:before,
#outer #dashboard ul.navigation.actions li a[href$="/invitations"]:hover:before {
  color: #3a2a05 !important;
}

#outer #main ul.actions li a[data-method="delete"][href*="/works/"],
#outer #main ul.actions li a[href$="/confirm_delete"],
#outer #main ul.work.navigation.actions li a[data-method="delete"][href*="/works/"],
#outer #main ul.work.navigation.actions li a[href$="/confirm_delete"],
#outer #main ul.actions li a[href*="/orphans/new"],
#outer #main ul.work.navigation.actions li a[href*="/orphans/new"],
#outer #main ul.actions li a[href$="/chapters/manage"],
#outer #main ul.work.navigation.actions li a[href$="/chapters/manage"] {
  position: relative !important;
  padding-left: 30px !important;
}

#outer #main ul.actions li a[data-method="delete"][href*="/works/"]:before,
#outer #main ul.actions li a[href$="/confirm_delete"]:before,
#outer #main ul.work.navigation.actions li a[data-method="delete"][href*="/works/"]:before,
#outer #main ul.work.navigation.actions li a[href$="/confirm_delete"]:before,
#outer #main ul.actions li a[href*="/orphans/new"]:before,
#outer #main ul.work.navigation.actions li a[href*="/orphans/new"]:before,
#outer #main ul.actions li a[href$="/chapters/manage"]:before,
#outer #main ul.work.navigation.actions li a[href$="/chapters/manage"]:before {
  content: "" !important;
  width: 1px !important;
  height: 1px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  position: absolute !important;
  left: 8px !important;
  top: 50% !important;
  margin: -9px 0 0 !important;
  z-index: 2 !important;
}

#outer #main ul.actions li a[data-method="delete"][href*="/works/"]:before,
#outer #main ul.actions li a[href$="/confirm_delete"]:before,
#outer #main ul.work.navigation.actions li a[data-method="delete"][href*="/works/"]:before,
#outer #main ul.work.navigation.actions li a[href$="/confirm_delete"]:before {
  box-shadow: 7px 1px,8px 1px,9px 1px,10px 1px,7px 2px,10px 2px,2px 3px,3px 3px,4px 3px,5px 3px,6px 3px,7px 3px,8px 3px,9px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,15px 3px,2px 4px,3px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,14px 4px,15px 4px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,4px 6px,5px 6px,6px 6px,7px 6px,8px 6px,9px 6px,10px 6px,11px 6px,12px 6px,13px 6px,14px 6px,4px 7px,14px 7px,4px 8px,5px 8px,7px 8px,9px 8px,11px 8px,13px 8px,14px 8px,5px 9px,7px 9px,9px 9px,11px 9px,13px 9px,5px 10px,7px 10px,9px 10px,11px 10px,13px 10px,5px 11px,7px 11px,9px 11px,11px 11px,13px 11px,5px 12px,7px 12px,9px 12px,11px 12px,13px 12px,5px 13px,7px 13px,9px 13px,11px 13px,13px 13px,5px 14px,7px 14px,9px 14px,11px 14px,13px 14px,5px 15px,13px 15px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px !important;
}

#outer #main ul.actions li a[href*="/orphans/new"]:before,
#outer #main ul.work.navigation.actions li a[href*="/orphans/new"]:before {
  box-shadow: 2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,2px 2px,15px 2px,2px 3px,15px 3px,2px 4px,4px 4px,5px 4px,6px 4px,7px 4px,8px 4px,9px 4px,10px 4px,11px 4px,12px 4px,13px 4px,15px 4px,2px 5px,15px 5px,2px 6px,15px 6px,2px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,15px 7px,2px 8px,15px 8px,2px 9px,2px 10px,14px 10px,2px 11px,11px 11px,12px 11px,13px 11px,14px 11px,2px 12px,4px 12px,5px 12px,6px 12px,8px 12px,9px 12px,10px 12px,11px 12px,13px 12px,15px 12px,2px 13px,4px 13px,6px 13px,7px 13px,8px 13px,9px 13px,11px 13px,12px 13px,13px 13px,15px 13px,3px 14px,4px 14px,5px 14px,6px 14px,15px 14px,3px 15px,15px 15px,4px 16px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px !important;
}

#outer #main ul.actions li a[href$="/chapters/manage"]:before,
#outer #main ul.work.navigation.actions li a[href$="/chapters/manage"]:before {
  box-shadow: 1px 1px,2px 1px,3px 1px,4px 1px,5px 1px,6px 1px,7px 1px,8px 1px,9px 1px,10px 1px,11px 1px,12px 1px,13px 1px,14px 1px,15px 1px,16px 1px,1px 2px,3px 2px,4px 2px,6px 2px,7px 2px,16px 2px,1px 3px,10px 3px,11px 3px,12px 3px,13px 3px,14px 3px,16px 3px,1px 4px,3px 4px,4px 4px,6px 4px,7px 4px,16px 4px,1px 5px,2px 5px,3px 5px,4px 5px,5px 5px,6px 5px,7px 5px,8px 5px,9px 5px,10px 5px,11px 5px,12px 5px,13px 5px,14px 5px,15px 5px,16px 5px,1px 7px,2px 7px,3px 7px,4px 7px,5px 7px,6px 7px,7px 7px,8px 7px,9px 7px,10px 7px,11px 7px,12px 7px,13px 7px,14px 7px,15px 7px,16px 7px,1px 8px,3px 8px,4px 8px,6px 8px,7px 8px,16px 8px,1px 9px,10px 9px,11px 9px,12px 9px,13px 9px,14px 9px,16px 9px,1px 10px,3px 10px,4px 10px,6px 10px,7px 10px,16px 10px,1px 11px,2px 11px,3px 11px,4px 11px,5px 11px,6px 11px,7px 11px,8px 11px,9px 11px,10px 11px,11px 11px,12px 11px,13px 11px,14px 11px,15px 11px,16px 11px,1px 12px,2px 12px,3px 12px,4px 12px,5px 12px,6px 12px,7px 12px,8px 12px,9px 12px,10px 12px,11px 12px,12px 12px,13px 12px,14px 12px,15px 12px,16px 12px,1px 13px,3px 13px,4px 13px,6px 13px,7px 13px,16px 13px,1px 14px,10px 14px,11px 14px,12px 14px,13px 14px,14px 14px,16px 14px,1px 15px,3px 15px,4px 15px,6px 15px,7px 15px,16px 15px,1px 16px,2px 16px,3px 16px,4px 16px,5px 16px,6px 16px,7px 16px,8px 16px,9px 16px,10px 16px,11px 16px,12px 16px,13px 16px,14px 16px,15px 16px,16px 16px !important;
}

#outer #main ul.actions li a[data-method="delete"][href*="/works/"]:hover:before,
#outer #main ul.actions li a[href$="/confirm_delete"]:hover:before,
#outer #main ul.work.navigation.actions li a[data-method="delete"][href*="/works/"]:hover:before,
#outer #main ul.work.navigation.actions li a[href$="/confirm_delete"]:hover:before,
#outer #main ul.actions li a[href*="/orphans/new"]:hover:before,
#outer #main ul.work.navigation.actions li a[href*="/orphans/new"]:hover:before,
#outer #main ul.actions li a[href$="/chapters/manage"]:hover:before,
#outer #main ul.work.navigation.actions li a[href$="/chapters/manage"]:hover:before {
  color: #3a2a05 !important;
}

#outer #main #stat_chart svg>rect {
  display: none !important;
}

#outer #main #stat_chart svg {
  filter: brightness(0) invert(6.4%) sepia(93.1%) saturate(355.7%) hue-rotate(4deg) brightness(232.5%) contrast(103.9%) !important;
}

#outer #header .heading a,
#outer #header h2.collections,
#outer #main h1,
#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading,
#outer #main .chapter .title,
#outer #main fieldset legend,
#outer #main .splash .module h3.heading,
#outer #main .splash .module h4.heading,
#outer #main .listbox .heading,
#outer #main li.comment h4.heading,
#outer #dashboard .heading,
#outer #dashboard h4.heading,
#outer #dashboard h4.landmark.heading,
#outer #footer h4.heading,
#modal .heading {
  font-weight: bold !important;
  font-synthesis: none !important;
}

#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter .title a,
#outer #main #workskin .chapter .title span,
#outer #main .chapter .title,
#outer #main .chapter .title a,
#outer .chapter .title,
#outer #main .preface .title,
#outer #main .preface .title a,
#outer #main .blurb h4.heading a,
#outer #main .blurb h4.heading a:link,
#outer #main .blurb h4.heading a:visited,
#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:first-of-type,
#outer #main li.blurb h4.heading a,
#outer #main li.blurb h4.heading a[rel="author"],
#outer #main li.blurb h4.heading a:first-of-type,
#outer #main .byline,
#outer #main .byline a,
#outer #main h5.byline.heading,
#outer #main h5.byline.heading a,
#outer #main .preface .byline,
#outer #main .preface .byline a,
#outer #main a[rel="author"],
#outer #main .blurb .header h4.heading a[rel="author"] {
  font-weight: bold !important;
  font-synthesis: none !important;
}

#outer#outer#outer#outer #header {
  background: #fffdf2 !important;
  border-bottom: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #header ul.primary,
#outer#outer#outer#outer #header .primary.navigation {
  background: #fdf4d8 !important;
  border-top: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #header .heading {
  border-bottom: 2px solid #3a2a05 !important;
}

#outer#outer#outer#outer #header h1.heading a,
#outer#outer#outer#outer #header .heading a {
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main:before {
  background-color: #e0a800 !important;
  background-image: linear-gradient(#fffdf2,#fffdf2),linear-gradient(#a07c14,#a07c14),linear-gradient(#e0a800,#e0a800),linear-gradient(#e0a800,#e0a800),linear-gradient(to bottom,#fff6cf 1px,#e0a800 1px) !important;
  border-bottom: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #main:after {
  background-color: #fbe9b0 !important;
  background-image: linear-gradient(#fffdf2,#fffdf2),linear-gradient(#a07c14,#a07c14),linear-gradient(#fbe9b0,#fbe9b0),linear-gradient(#a07c14,#a07c14) !important;
}

#outer#outer#outer#outer #main h2.heading {
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  padding: 0 !important;
  margin: 4px 0 26px !important;
  text-align: center !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main h2.heading a {
  color: #3a2a05 !important;
  background: transparent !important;
}

#outer#outer#outer#outer #main h2.heading:after {
  background-image: linear-gradient(to bottom,#8a6a10 1px,transparent 1px) !important;
  background-size: 100% 2px !important;
}

#outer#outer#outer#outer #dashboard {
  background: #fbe9b0 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

#outer#outer#outer#outer #dashboard .current,
#outer#outer#outer#outer #dashboard span.current,
#outer#outer#outer#outer #dashboard a:hover,
#outer#outer#outer#outer #dashboard a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #dashboard .heading,
#outer#outer#outer#outer #dashboard h4.heading {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main li.blurb {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb .header>h4.heading,
#outer#outer#outer#outer #main .blurb h4.heading {
  background-color: #f7d97a !important;
  background-image: none !important;
  border-bottom: 1px solid #a07c14 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb h4.heading a,
#outer#outer#outer#outer #main .blurb h4.heading a:link,
#outer#outer#outer#outer #main .blurb h4.heading a:visited,
#outer#outer#outer#outer #main li.blurb h4.heading a {
  background: transparent !important;
  background-color: transparent !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb h4.heading a:hover,
#outer#outer#outer#outer #main .blurb h4.heading a:focus,
#outer#outer#outer#outer #main li.blurb h4.heading a:hover {
  background-color: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb h4.heading:before {
  background: #fffdf2 !important;
  border-color: #a07c14 !important;
  box-shadow: 0 0 0 2px #f7d97a !important;
}

#outer#outer#outer#outer #main .blurb .header>h5.fandoms,
#outer#outer#outer#outer #main .blurb h5.fandoms {
  background: #fdf4d8 !important;
  border-bottom: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #main .blurb h5.fandoms a,
#outer#outer#outer#outer #main .blurb h5.fandoms a.tag {
  background: #f2c73f !important;
  border: 1px solid #a07c14 !important;
  padding: 0 5px !important;
  display: inline-block !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb h5.fandoms a:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb dl.stats {
  background: #fdf4d8 !important;
  border-top: 1px solid #a07c14 !important;
  padding: 5px 14px !important;
  margin: 12px 0 -12px !important;
}

#outer#outer#outer#outer #main .blurb dl.stats dt,
#outer#outer#outer#outer #main .blurb dl.stats dd {
  color: #6d5716 !important;
}

#outer#outer#outer#outer #main dl.stats dd.kudos,
#outer#outer#outer#outer #main dl.stats dd.kudos a,
#outer#outer#outer#outer #main .blurb dd.kudos a {
  color: #7a5c0c !important;
  font-weight: bold !important;
}

#outer#outer#outer#outer #main .blurb .required-tags .rating-general-audience,
#outer#outer#outer#outer #main .blurb .required-tags .rating-teen,
#outer#outer#outer#outer #main .blurb .required-tags .warning-no,
#outer#outer#outer#outer #main .blurb .required-tags .warning-choosenotto,
#outer#outer#outer#outer #main .blurb .required-tags .category-none,
#outer#outer#outer#outer #main .blurb .required-tags .category-multi,
#outer#outer#outer#outer #main .blurb .required-tags .category-femslash,
#outer#outer#outer#outer #main .blurb .required-tags .category-het,
#outer#outer#outer#outer #main .blurb .required-tags .category-slash,
#outer#outer#outer#outer #main .blurb .required-tags .category-gen,
#outer#outer#outer#outer #main .blurb .required-tags .category-other,
#outer#outer#outer#outer #main .blurb .required-tags .complete-yes,
#outer#outer#outer#outer #main .blurb .required-tags .complete-no {
  background: #fbe9b0 !important;
  border: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #main .blurb .required-tags .rating-explicit,
#outer#outer#outer#outer #main .blurb .required-tags .rating-mature,
#outer#outer#outer#outer #main .blurb .required-tags .warning-yes {
  background: #e0a800 !important;
  border: 1px solid #e0a800 !important;
}

#outer#outer#outer#outer #main .blurb .tags a,
#outer#outer#outer#outer #main .blurb .tags a.tag,
#outer#outer#outer#outer #main dl.meta .tags a,
#outer#outer#outer#outer #main dl.meta .tags a.tag {
  background: #fbe9b0 !important;
  border: 1px solid #a07c14 !important;
  padding: 0 5px !important;
  margin: 0 2px 3px 0 !important;
  display: inline-block !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .blurb .tags li.relationships a,
#outer#outer#outer#outer #main dl.meta dd.relationship a {
  background: #f7d97a !important;
}

#outer#outer#outer#outer #main .blurb .tags li.characters a,
#outer#outer#outer#outer #main dl.meta dd.character a {
  background: #fdf4d8 !important;
}

#outer#outer#outer#outer #main .blurb .tags li.warnings a,
#outer#outer#outer#outer #main .blurb .tags li.warnings a.tag,
#outer#outer#outer#outer #main .blurb .tags li.warnings strong a {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border: 1px solid #e0a800 !important;
  padding: 0 5px !important;
  display: inline-block !important;
}

#outer#outer#outer#outer #main .blurb .tags a:hover,
#outer#outer#outer#outer #main .blurb .tags a:focus,
#outer#outer#outer#outer #main dl.meta .tags a:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border-color: #e0a800 !important;
}

#outer#outer#outer#outer #main .blurb .summary,
#outer#outer#outer#outer #main .blurb blockquote.userstuff {
  background: #fffdf2 !important;
  border-left: 3px solid #f2c73f !important;
  padding-left: 10px !important;
}

#outer#outer#outer#outer #main .listbox {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

#outer#outer#outer#outer #main .listbox .heading,
#outer#outer#outer#outer #main .listbox>.heading {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main .index li:nth-of-type(even):not(.blurb),
#outer#outer#outer#outer #main dl.index dd:nth-of-type(even),
#outer#outer#outer#outer #main .statistics .index li:nth-of-type(even),
#outer#outer#outer#outer #main .listbox .index li:nth-of-type(even) {
  background: #fdf4d8 !important;
}

#outer#outer#outer#outer #main tr:nth-of-type(even) td {
  background: #fdf4d8 !important;
}

#outer#outer#outer#outer #main th {
  background: #f7d97a !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer .preface .title,
#outer#outer#outer#outer .chapter .title {
  background: transparent !important;
  border: 0 !important;
  padding: 0 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer .chapter .title a,
#outer#outer#outer#outer .preface .title a {
  color: #3a2a05 !important;
  background: transparent !important;
}

#outer#outer#outer#outer .chapter .title:before,
#outer#outer#outer#outer .chapter .title:after {
  background-image: linear-gradient(to bottom,#8a6a10 1px,transparent 1px) !important;
  background-size: 100% 2px !important;
}

#outer#outer#outer#outer #workskin h3.heading {
  background: #f7d97a !important;
  border: 1px solid #a07c14 !important;
  padding: 2px 10px !important;
}

#outer#outer#outer#outer #main .preface .byline {
  background: #fdf4d8 !important;
  border: 1px solid #a07c14 !important;
  padding: 3px 10px !important;
}

#outer#outer#outer#outer #main .preface .summary blockquote.userstuff,
#outer#outer#outer#outer #main .preface .notes blockquote.userstuff {
  background: #fdf4d8 !important;
  border: 1px solid #a07c14 !important;
  padding: 8px 12px !important;
}

#outer#outer#outer#outer #main .userstuff blockquote {
  background: #fdf4d8 !important;
  border-left: 3px solid #e0a800 !important;
  padding: 8px 14px !important;
  margin: 1em 0 !important;
}

#outer#outer#outer#outer #main .userstuff code,
#outer#outer#outer#outer #main .userstuff kbd,
#outer#outer#outer#outer #main .userstuff samp,
#outer#outer#outer#outer #main .userstuff tt {
  background: #fbe9b0 !important;
  border: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #main .userstuff pre {
  background: #fbe9b0 !important;
  border: 1px solid #a07c14 !important;
  padding: 10px 12px !important;
}

#outer#outer#outer#outer #main .userstuff hr {
  border-top-color: #f2c73f !important;
}

#outer#outer#outer#outer #main .userstuff a {
  border-bottom: 1px dotted #7a5c0c !important;
  color: #7a5c0c !important;
}

#outer#outer#outer#outer #main .userstuff a:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main li.comment,
#outer#outer#outer#outer #main div.comment {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  box-shadow: 2px 2px 0 #3a2a05 !important;
}

#outer#outer#outer#outer #main .thread .thread li.comment {
  background: #fdf4d8 !important;
}

#outer#outer#outer#outer #main .thread .thread .thread li.comment {
  background: #fbe9b0 !important;
}

#outer#outer#outer#outer #main .thread .thread .thread .thread li.comment {
  background: #f7d97a !important;
}

#outer#outer#outer#outer #main li.comment h4.heading,
#outer#outer#outer#outer #main li.comment .byline {
  background: #f7d97a !important;
  border-bottom: 1px solid #a07c14 !important;
  margin: -14px -16px 10px !important;
  padding: 4px 12px !important;
}

#outer#outer#outer#outer #main li.comment .posted {
  color: #6d5716 !important;
}

#outer#outer#outer#outer #main p.kudos {
  background: #fdf4d8 !important;
  border-color: #a07c14 !important;
  box-shadow: inset 0 0 0 2px #fdf4d8,inset 0 0 0 3px #a07c14,3px 3px 0 #3a2a05 !important;
}

#outer#outer#outer#outer #main p.kudos a {
  color: #7a5c0c !important;
}

#outer#outer#outer#outer #main input,
#outer#outer#outer#outer #main textarea,
#outer#outer#outer#outer #main select {
  background: #fdf4d8 !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
}

#outer#outer#outer#outer #main input:focus,
#outer#outer#outer#outer #main textarea:focus,
#outer#outer#outer#outer #main select:focus {
  background: #fffdf2 !important;
  border-color: #e0a800 !important;
}

#outer#outer#outer#outer #main fieldset {
  background: #fffdf2 !important;
  border: 1px solid #a07c14 !important;
  padding: 12px 14px !important;
  margin: 0 0 16px !important;
}

#outer#outer#outer#outer #main fieldset fieldset {
  background: #fdf4d8 !important;
}

#outer#outer#outer#outer #main fieldset legend {
  background: #f2c73f !important;
  color: #3a2a05 !important;
  border: 1px solid #a07c14 !important;
  padding: 2px 10px !important;
}

#outer#outer#outer#outer #main .actions a,
#outer#outer#outer#outer #main .actions a:link,
#outer#outer#outer#outer #main .actions a:visited,
#outer#outer#outer#outer #main .actions input,
#outer#outer#outer#outer #main .action,
#outer#outer#outer#outer #main button,
#outer#outer#outer#outer #main input[type="submit"] {
  background: #fffdf2 !important;
}

#outer#outer#outer#outer #main .actions a:hover,
#outer#outer#outer#outer #main .actions a:focus,
#outer#outer#outer#outer #main .action:hover,
#outer#outer#outer#outer #main button:hover,
#outer#outer#outer#outer #main input[type="submit"]:hover {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border-color: #e0a800 !important;
}

#outer#outer#outer#outer #main .actions .selected,
#outer#outer#outer#outer #main .actions .current,
#outer#outer#outer#outer #main .navigation .current {
  background: #e0a800 !important;
  color: #3a2a05 !important;
  border-color: #e0a800 !important;
}

#outer#outer#outer#outer #footer {
  background: #e0a800 !important;
}

#outer#outer#outer#outer #footer h3,
#outer#outer#outer#outer #footer h4,
#outer#outer#outer#outer #footer p,
#outer#outer#outer#outer #footer li,
#outer#outer#outer#outer #footer ul,
#outer#outer#outer#outer #footer a,
#outer#outer#outer#outer #footer a:link,
#outer#outer#outer#outer #footer a:visited {
  color: #fffdf2 !important;
  background: transparent !important;
}

#outer#outer#outer#outer #footer:before {
  color: #fffdf2 !important;
}

#outer#outer#outer#outer #footer h4.heading {
  border-bottom-color: #fffdf2 !important;
}

#outer#outer#outer#outer #footer a:hover,
#outer#outer#outer#outer #footer a:focus {
  background: #fffdf2 !important;
  color: #e0a800 !important;
}

#outer#outer#outer#outer #footer input[type="submit"] {
  background: #e0a800 !important;
  color: #fffdf2 !important;
  border-color: #fffdf2 !important;
}

#outer#outer#outer#outer #footer input[type="submit"]:hover {
  background: #fffdf2 !important;
  color: #e0a800 !important;
}

#outer#outer#outer#outer a:hover,
#outer#outer#outer#outer a:focus {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

::selection {
  background: #e0a800 !important;
  color: #3a2a05 !important;
}

#outer#outer#outer#outer #main #stat_chart {
  background: transparent !important;
  filter: none !important;
}

#outer#outer#outer#outer #main #stat_chart svg {
  filter: none !important;
  background: transparent !important;
}

#outer#outer#outer#outer #main #stat_chart svg rect,
#outer#outer#outer#outer #main #stat_chart svg circle,
#outer#outer#outer#outer #main #stat_chart svg .bar {
  fill: #e0a800 !important;
}

#outer#outer#outer#outer #main #stat_chart svg line,
#outer#outer#outer#outer #main #stat_chart svg polyline,
#outer#outer#outer#outer #main #stat_chart svg path {
  stroke: #a07c14 !important;
  fill: none !important;
}

#outer#outer#outer#outer #main #stat_chart svg text,
#outer#outer#outer#outer #main #stat_chart svg tspan {
  fill: #6d5716 !important;
  stroke: none !important;
}

#outer#outer#outer#outer #header .heading:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  top: 0 !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  color: #ecd489 !important;
  box-shadow: 61px 0 #fdf1c8,56px 1px #fdf1c8,62px 1px #fdf1c8,54px 2px #fdf1c8,63px 2px #fdf1c8,51px 3px #fdf1c8,53px 3px #fdf1c8,64px 3px #fdf1c8,49px 4px #fdf1c8,50px 4px #fdf1c8,65px 4px #fdf1c8,48px 5px #fdf1c8,66px 5px #fdf1c8,46px 6px #fdf1c8,67px 6px #fdf1c8,43px 7px #fdf1c8,45px 7px #fdf1c8,68px 7px #fdf1c8,41px 8px,42px 8px #fdf1c8,69px 8px #fdf1c8,40px 9px,70px 9px #fdf1c8,38px 10px,71px 10px #fdf1c8,35px 11px,37px 11px,72px 11px #fdf1c8,32px 12px,34px 12px,73px 12px #fdf1c8,31px 13px,74px 13px #fdf1c8,30px 14px,75px 14px #fdf1c8,27px 15px,29px 15px,76px 15px #fdf1c8,26px 16px,74px 16px #fdf1c8,77px 16px #fdf1c8,24px 17px,75px 17px #fdf1c8,78px 17px #fdf1c8,23px 18px,79px 18px #fdf1c8,69px 19px #fdf1c8,22px 20px,66px 20px #fdf1c8,68px 20px #fdf1c8,19px 21px,21px 21px,23px 21px,67px 21px #fdf1c8,18px 22px,20px 22px,22px 22px,24px 22px,64px 22px #fdf1c8,17px 23px,19px 23px,21px 23px,23px 23px,25px 23px,61px 23px #fdf1c8,18px 24px,20px 24px,22px 24px,24px 24px,26px 24px,60px 24px #fdf1c8,76px 24px #fdf1c8,17px 25px,19px 25px,21px 25px,23px 25px,25px 25px,27px 25px,16px 26px,18px 26px,20px 26px,22px 26px,24px 26px,26px 26px,28px 26px,56px 26px #fdf1c8,74px 26px #fdf1c8,78px 26px #fdf1c8,17px 27px,19px 27px,21px 27px,23px 27px,25px 27px,27px 27px,29px 27px,53px 27px #fdf1c8,16px 28px,18px 28px,20px 28px,22px 28px,24px 28px,26px 28px,28px 28px,30px 28px,52px 28px #fdf1c8,68px 28px #fdf1c8,72px 28px #fdf1c8,76px 28px #fdf1c8,17px 29px,19px 29px,21px 29px,23px 29px,25px 29px,27px 29px,29px 29px,31px 29px,51px 29px #fdf1c8,16px 30px,18px 30px,20px 30px,22px 30px,24px 30px,26px 30px,28px 30px,30px 30px,32px 30px,48px 30px #fdf1c8,66px 30px #fdf1c8,70px 30px #f2c73f,71px 30px #f2c73f,72px 30px #f2c73f,74px 30px #fdf1c8,78px 30px #fdf1c8,17px 31px,19px 31px,21px 31px,23px 31px,25px 31px,27px 31px,29px 31px,31px 31px,33px 31px,45px 31px #fdf1c8,69px 31px #f2c73f,70px 31px #f2c73f,71px 31px #f2c73f,72px 31px #f2c73f,73px 31px #f2c73f,75px 31px #fdf1c8,16px 32px,18px 32px,20px 32px,22px 32px,24px 32px,26px 32px,28px 32px,30px 32px,32px 32px,34px 32px,36px 32px,42px 32px #fdf1c8,60px 32px #fdf1c8,64px 32px #f2c73f,65px 32px #f2c73f,66px 32px #f2c73f,67px 32px #f2c73f,69px 32px #f2c73f,71px 32px #f2c73f,72px 32px #f2c73f,74px 32px #fdf1c8,76px 32px #fdf1c8,17px 33px,19px 33px,21px 33px,23px 33px,25px 33px,27px 33px,29px 33px,31px 33px,33px 33px,35px 33px,65px 33px #f2c73f,66px 33px #f2c73f,67px 33px #f2c73f,68px 33px #f2c73f,69px 33px #f2c73f,70px 33px #f2c73f,71px 33px #f2c73f,72px 33px #f2c73f,73px 33px #f2c73f,75px 33px #fdf1c8,16px 34px,18px 34px,20px 34px,22px 34px,24px 34px,26px 34px,28px 34px,30px 34px,32px 34px,34px 34px,36px 34px,40px 34px,58px 34px #fdf1c8,62px 34px #f2c73f,64px 34px #f2c73f,66px 34px #f2c73f,67px 34px #f2c73f,68px 34px #f2c73f,69px 34px #f2c73f,70px 34px #f2c73f,71px 34px #f2c73f,72px 34px #f2c73f,74px 34px #fdf1c8,78px 34px #fdf1c8,17px 35px,19px 35px,21px 35px,23px 35px,25px 35px,27px 35px,29px 35px,31px 35px,33px 35px,35px 35px,37px 35px,38px 35px,61px 35px #f2c73f,62px 35px #f2c73f,63px 35px #f2c73f,64px 35px #f2c73f,65px 35px #f2c73f,66px 35px #f2c73f,67px 35px #f2c73f,68px 35px #f2c73f,69px 35px #f2c73f,70px 35px #f2c73f,71px 35px #f2c73f,72px 35px #f2c73f,73px 35px #f2c73f,75px 35px #fdf1c8,16px 36px,18px 36px,20px 36px,22px 36px,24px 36px,26px 36px,28px 36px,30px 36px,32px 36px,34px 36px,36px 36px,40px 36px,52px 36px #fdf1c8,56px 36px #f2c73f,57px 36px #f2c73f,58px 36px #f2c73f,59px 36px #f2c73f,61px 36px #f2c73f,63px 36px #f2c73f,64px 36px #f2c73f,65px 36px #f2c73f,66px 36px #f2c73f,67px 36px #f2c73f,68px 36px #f2c73f,69px 36px #f2c73f,70px 36px #f2c73f,71px 36px #f2c73f,72px 36px #f2c73f,74px 36px #fdf1c8,76px 36px #fdf1c8,17px 37px,19px 37px,21px 37px,23px 37px,25px 37px,27px 37px,29px 37px,31px 37px,33px 37px,35px 37px,37px 37px,39px 37px,57px 37px #f2c73f,58px 37px #f2c73f,59px 37px #f2c73f,60px 37px #f2c73f,61px 37px #f2c73f,62px 37px #f2c73f,63px 37px #f2c73f,64px 37px #f2c73f,65px 37px #f2c73f,66px 37px #f2c73f,67px 37px #f2c73f,68px 37px #f2c73f,69px 37px #f2c73f,70px 37px #f2c73f,71px 37px #f2c73f,72px 37px #f2c73f,73px 37px #f2c73f,75px 37px #fdf1c8,16px 38px,18px 38px,20px 38px,22px 38px,24px 38px,26px 38px,28px 38px,30px 38px,32px 38px,34px 38px,36px 38px,40px 38px,50px 38px #fdf1c8,54px 38px #f2c73f,55px 38px #f2c73f,56px 38px #f2c73f,58px 38px #f2c73f,59px 38px #f2c73f,60px 38px #f2c73f,61px 38px #f2c73f,62px 38px #f2c73f,64px 38px #f2c73f,65px 38px #f2c73f,66px 38px #f2c73f,67px 38px #f2c73f,68px 38px #f2c73f,69px 38px #f2c73f,70px 38px #f2c73f,71px 38px #f2c73f,72px 38px #f2c73f,74px 38px #fdf1c8,78px 38px #fdf1c8,17px 39px,19px 39px,21px 39px,23px 39px,25px 39px,27px 39px,29px 39px,31px 39px,33px 39px,35px 39px,37px 39px,39px 39px,41px 39px,53px 39px #f2c73f,54px 39px #f2c73f,55px 39px #f2c73f,56px 39px #f2c73f,57px 39px #f2c73f,58px 39px #f2c73f,59px 39px #f2c73f,60px 39px #f2c73f,63px 39px #fdf1c8,65px 39px #f2c73f,66px 39px #f2c73f,67px 39px #f2c73f,68px 39px #f2c73f,69px 39px #f2c73f,70px 39px #f2c73f,71px 39px #f2c73f,72px 39px #f2c73f,73px 39px #f2c73f,75px 39px #fdf1c8,16px 40px,18px 40px,20px 40px,22px 40px,24px 40px,26px 40px,28px 40px,30px 40px,32px 40px,34px 40px,36px 40px,40px 40px,42px 40px #fdf1c8,44px 40px #fdf1c8,48px 40px #f2c73f,49px 40px #f2c73f,50px 40px #f2c73f,51px 40px #f2c73f,53px 40px #f2c73f,55px 40px #f2c73f,56px 40px #f2c73f,57px 40px #f2c73f,58px 40px #f2c73f,59px 40px #f2c73f,66px 40px #f2c73f,67px 40px #f2c73f,68px 40px #f2c73f,69px 40px #f2c73f,70px 40px #f2c73f,71px 40px #f2c73f,72px 40px #f2c73f,74px 40px #fdf1c8,76px 40px #fdf1c8,17px 41px,19px 41px,21px 41px,23px 41px,25px 41px,27px 41px,29px 41px,31px 41px,33px 41px,35px 41px,37px 41px,39px 41px,41px 41px,43px 41px #fdf1c8,49px 41px #f2c73f,50px 41px #f2c73f,51px 41px #f2c73f,52px 41px #f2c73f,53px 41px #f2c73f,54px 41px #f2c73f,55px 41px #f2c73f,56px 41px #f2c73f,57px 41px #f2c73f,58px 41px #f2c73f,66px 41px #f2c73f,67px 41px #f2c73f,68px 41px #f2c73f,69px 41px #f2c73f,70px 41px #f2c73f,71px 41px #f2c73f,72px 41px #f2c73f,73px 41px #f2c73f,75px 41px #fdf1c8,16px 42px,18px 42px,20px 42px,22px 42px,24px 42px,26px 42px,28px 42px,30px 42px,32px 42px,34px 42px,36px 42px,40px 42px,42px 42px #fdf1c8,44px 42px #fdf1c8,46px 42px #f2c73f,47px 42px #f2c73f,48px 42px #f2c73f,50px 42px #f2c73f,51px 42px #f2c73f,52px 42px #f2c73f,53px 42px #f2c73f,54px 42px #f2c73f,55px 42px #f2c73f,56px 42px #f2c73f,57px 42px #f2c73f,58px 42px #f2c73f,65px 42px #f2c73f,66px 42px #f2c73f,67px 42px #f2c73f,68px 42px #f2c73f,69px 42px #f2c73f,70px 42px #f2c73f,71px 42px #f2c73f,72px 42px #f2c73f,74px 42px #fdf1c8,78px 42px #fdf1c8,17px 43px,19px 43px,21px 43px,23px 43px,25px 43px,27px 43px,29px 43px,31px 43px,33px 43px,35px 43px,37px 43px,39px 43px,41px 43px,43px 43px #fdf1c8,47px 43px #f2c73f,48px 43px #f2c73f,49px 43px #f2c73f,50px 43px #f2c73f,51px 43px #f2c73f,52px 43px #f2c73f,53px 43px #f2c73f,54px 43px #f2c73f,55px 43px #f2c73f,56px 43px #f2c73f,57px 43px #f2c73f,58px 43px #f2c73f,67px 43px #f2c73f,68px 43px #f2c73f,69px 43px #f2c73f,70px 43px #f2c73f,71px 43px #f2c73f,72px 43px #f2c73f,73px 43px #f2c73f,75px 43px #fdf1c8,16px 44px,18px 44px,20px 44px,22px 44px,24px 44px,26px 44px,28px 44px,30px 44px,32px 44px,34px 44px,36px 44px,40px 44px,42px 44px #fdf1c8,44px 44px #fdf1c8,47px 44px #f2c73f,48px 44px #f2c73f,49px 44px #f2c73f,50px 44px #f2c73f,51px 44px #f2c73f,52px 44px #f2c73f,53px 44px #f2c73f,58px 44px #f2c73f,59px 44px #f2c73f,65px 44px #f2c73f,67px 44px #f2c73f,68px 44px #f2c73f,69px 44px #f2c73f,70px 44px #f2c73f,71px 44px #f2c73f,72px 44px #f2c73f,74px 44px #fdf1c8,76px 44px #fdf1c8,17px 45px,19px 45px,21px 45px,23px 45px,25px 45px,27px 45px,29px 45px,31px 45px,33px 45px,35px 45px,37px 45px,39px 45px,41px 45px,43px 45px #fdf1c8,47px 45px #f2c73f,48px 45px #f2c73f,49px 45px #f2c73f,50px 45px #f2c73f,51px 45px #f2c73f,52px 45px #f2c73f,53px 45px #f2c73f,54px 45px #f2c73f,55px 45px #f2c73f,60px 45px #fdf1c8,64px 45px #f2c73f,65px 45px #f2c73f,67px 45px #f2c73f,68px 45px #f2c73f,69px 45px #f2c73f,70px 45px #f2c73f,71px 45px #f2c73f,72px 45px #f2c73f,73px 45px #f2c73f,75px 45px #fdf1c8,16px 46px,18px 46px,20px 46px,22px 46px,24px 46px,26px 46px,28px 46px,30px 46px,32px 46px,34px 46px,36px 46px,40px 46px,42px 46px #fdf1c8,44px 46px #fdf1c8,46px 46px #f2c73f,47px 46px #f2c73f,48px 46px #f2c73f,49px 46px #f2c73f,50px 46px #f2c73f,51px 46px #f2c73f,52px 46px #f2c73f,53px 46px #f2c73f,54px 46px #f2c73f,55px 46px #f2c73f,56px 46px #f2c73f,57px 46px #f2c73f,64px 46px #f2c73f,68px 46px #f2c73f,69px 46px #f2c73f,70px 46px #f2c73f,71px 46px #f2c73f,72px 46px #f2c73f,74px 46px #fdf1c8,78px 46px #fdf1c8,17px 47px,19px 47px,21px 47px,23px 47px,25px 47px,27px 47px,29px 47px,31px 47px,33px 47px,35px 47px,37px 47px,39px 47px,41px 47px,43px 47px #fdf1c8,47px 47px #f2c73f,48px 47px #f2c73f,49px 47px #f2c73f,50px 47px #f2c73f,51px 47px #f2c73f,52px 47px #f2c73f,53px 47px #f2c73f,54px 47px #f2c73f,55px 47px #f2c73f,56px 47px #f2c73f,57px 47px #f2c73f,58px 47px #f2c73f,64px 47px #f2c73f,65px 47px #f2c73f,66px 47px #f2c73f,67px 47px #f2c73f,68px 47px #f2c73f,69px 47px #f2c73f,70px 47px #f2c73f,71px 47px #f2c73f,72px 47px #f2c73f,73px 47px #f2c73f,75px 47px #fdf1c8,16px 48px,18px 48px,20px 48px,22px 48px,24px 48px,26px 48px,28px 48px,30px 48px,32px 48px,34px 48px,36px 48px,40px 48px,42px 48px #fdf1c8,44px 48px #fdf1c8,47px 48px #f2c73f,48px 48px #f2c73f,49px 48px #f2c73f,50px 48px #f2c73f,51px 48px #f2c73f,52px 48px #f2c73f,53px 48px #f2c73f,54px 48px #f2c73f,55px 48px #f2c73f,56px 48px #f2c73f,57px 48px #f2c73f,59px 48px #f2c73f,60px 48px #f2c73f,61px 48px #f2c73f,63px 48px #f2c73f,64px 48px #f2c73f,65px 48px #f2c73f,67px 48px #f2c73f,68px 48px #f2c73f,69px 48px #f2c73f,70px 48px #f2c73f,71px 48px #f2c73f,72px 48px #f2c73f,74px 48px #fdf1c8,76px 48px #fdf1c8,17px 49px,19px 49px,21px 49px,23px 49px,25px 49px,27px 49px,29px 49px,31px 49px,33px 49px,35px 49px,37px 49px,39px 49px,41px 49px,43px 49px #fdf1c8,47px 49px #f2c73f,48px 49px #f2c73f,49px 49px #f2c73f,50px 49px #f2c73f,51px 49px #f2c73f,52px 49px #f2c73f,53px 49px #f2c73f,54px 49px #f2c73f,55px 49px #f2c73f,56px 49px #f2c73f,59px 49px #f2c73f,60px 49px #f2c73f,61px 49px #f2c73f,62px 49px #f2c73f,63px 49px #f2c73f,64px 49px #f2c73f,65px 49px #f2c73f,66px 49px #f2c73f,67px 49px #f2c73f,68px 49px #f2c73f,69px 49px #f2c73f,70px 49px #f2c73f,71px 49px #f2c73f,72px 49px #f2c73f,73px 49px #f2c73f,75px 49px #fdf1c8,16px 50px,18px 50px,20px 50px,22px 50px,24px 50px,26px 50px,28px 50px,30px 50px,32px 50px,34px 50px,36px 50px,40px 50px,42px 50px #fdf1c8,44px 50px #fdf1c8,46px 50px #f2c73f,47px 50px #f2c73f,48px 50px #f2c73f,49px 50px #f2c73f,50px 50px #f2c73f,51px 50px #f2c73f,52px 50px #f2c73f,53px 50px #f2c73f,54px 50px #f2c73f,55px 50px #f2c73f,57px 50px #f2c73f,58px 50px #f2c73f,59px 50px #f2c73f,60px 50px #f2c73f,61px 50px #f2c73f,62px 50px #f2c73f,63px 50px #f2c73f,64px 50px #f2c73f,65px 50px #f2c73f,66px 50px #f2c73f,68px 50px #f2c73f,70px 50px #f2c73f,71px 50px #f2c73f,72px 50px #f2c73f,74px 50px #fdf1c8,78px 50px #fdf1c8,17px 51px,19px 51px,21px 51px,23px 51px,25px 51px,27px 51px,29px 51px,31px 51px,33px 51px,35px 51px,37px 51px,39px 51px,41px 51px,43px 51px #fdf1c8,47px 51px #f2c73f,48px 51px #f2c73f,49px 51px #f2c73f,50px 51px #f2c73f,51px 51px #f2c73f,52px 51px #f2c73f,53px 51px #f2c73f,57px 51px #f2c73f,58px 51px #f2c73f,59px 51px #f2c73f,60px 51px #f2c73f,61px 51px #f2c73f,62px 51px #f2c73f,63px 51px #f2c73f,64px 51px #f2c73f,65px 51px #f2c73f,66px 51px #f2c73f,67px 51px #f2c73f,68px 51px #f2c73f,69px 51px #f2c73f,70px 51px #f2c73f,71px 51px #f2c73f,72px 51px #f2c73f,16px 52px,18px 52px,20px 52px,22px 52px,24px 52px,26px 52px,28px 52px,30px 52px,32px 52px,34px 52px,36px 52px,40px 52px,42px 52px #fdf1c8,44px 52px #fdf1c8,47px 52px #f2c73f,48px 52px #f2c73f,49px 52px #f2c73f,50px 52px #f2c73f,51px 52px #f2c73f,52px 52px #f2c73f,55px 52px #f2c73f,56px 52px #f2c73f,57px 52px #f2c73f,58px 52px #f2c73f,59px 52px #f2c73f,60px 52px #f2c73f,61px 52px #f2c73f,62px 52px #f2c73f,63px 52px #f2c73f,65px 52px #f2c73f,67px 52px #f2c73f,69px 52px #f2c73f,70px 52px #f2c73f,71px 52px #f2c73f,72px 52px #f2c73f,76px 52px #fdf1c8,17px 53px,19px 53px,21px 53px,23px 53px,25px 53px,27px 53px,29px 53px,31px 53px,33px 53px,35px 53px,37px 53px,39px 53px,41px 53px,43px 53px #fdf1c8,47px 53px #f2c73f,48px 53px #f2c73f,49px 53px #f2c73f,50px 53px #f2c73f,51px 53px #f2c73f,52px 53px #f2c73f,55px 53px #f2c73f,56px 53px #f2c73f,57px 53px #f2c73f,58px 53px #f2c73f,59px 53px #f2c73f,60px 53px #f2c73f,61px 53px #f2c73f,62px 53px #f2c73f,63px 53px #f2c73f,64px 53px #f2c73f,65px 53px #f2c73f,66px 53px #f2c73f,67px 53px #f2c73f,68px 53px #f2c73f,69px 53px #f2c73f,16px 54px,18px 54px,20px 54px,22px 54px,24px 54px,26px 54px,28px 54px,30px 54px,32px 54px,34px 54px,36px 54px,40px 54px,42px 54px #fdf1c8,44px 54px #fdf1c8,46px 54px #f2c73f,47px 54px #f2c73f,48px 54px #f2c73f,49px 54px #f2c73f,50px 54px #f2c73f,51px 54px #f2c73f,52px 54px #f2c73f,53px 54px #f2c73f,54px 54px #f2c73f,55px 54px #f2c73f,56px 54px #f2c73f,57px 54px #f2c73f,58px 54px #f2c73f,60px 54px #f2c73f,62px 54px #f2c73f,64px 54px #f2c73f,65px 54px #f2c73f,66px 54px #f2c73f,67px 54px #f2c73f,74px 54px #fdf1c8,78px 54px #fdf1c8,102px 54px #e0a800,103px 54px #e0a800,17px 55px,19px 55px,21px 55px,23px 55px,25px 55px,27px 55px,29px 55px,31px 55px,33px 55px,35px 55px,37px 55px,39px 55px,41px 55px,43px 55px #fdf1c8,47px 55px #f2c73f,48px 55px #f2c73f,49px 55px #f2c73f,50px 55px #f2c73f,51px 55px #f2c73f,52px 55px #f2c73f,53px 55px #f2c73f,54px 55px #f2c73f,55px 55px #f2c73f,56px 55px #f2c73f,57px 55px #f2c73f,58px 55px #f2c73f,59px 55px #f2c73f,60px 55px #f2c73f,61px 55px #f2c73f,62px 55px #f2c73f,63px 55px #f2c73f,64px 55px #f2c73f,102px 55px #e0a800,103px 55px #e0a800,104px 55px #e0a800,105px 55px #e0a800,106px 55px #e0a800,16px 56px,18px 56px,20px 56px,22px 56px,24px 56px,26px 56px,28px 56px,30px 56px,32px 56px,34px 56px,36px 56px,40px 56px,42px 56px #fdf1c8,44px 56px #fdf1c8,47px 56px #f2c73f,48px 56px #f2c73f,49px 56px #f2c73f,50px 56px #f2c73f,51px 56px #f2c73f,52px 56px #f2c73f,53px 56px #f2c73f,54px 56px #f2c73f,55px 56px #f2c73f,57px 56px #f2c73f,59px 56px #f2c73f,61px 56px #f2c73f,62px 56px #f2c73f,63px 56px #f2c73f,64px 56px #f2c73f,72px 56px #fdf1c8,76px 56px #fdf1c8,102px 56px #e0a800,103px 56px #e0a800,104px 56px #e0a800,105px 56px #e0a800,106px 56px #e0a800,17px 57px,19px 57px,21px 57px,23px 57px,25px 57px,27px 57px,29px 57px,31px 57px,33px 57px,35px 57px,37px 57px,39px 57px,41px 57px,43px 57px #fdf1c8,47px 57px #f2c73f,48px 57px #f2c73f,49px 57px #f2c73f,50px 57px #f2c73f,51px 57px #f2c73f,52px 57px #f2c73f,53px 57px #f2c73f,54px 57px #f2c73f,55px 57px #f2c73f,56px 57px #f2c73f,57px 57px #f2c73f,58px 57px #f2c73f,59px 57px #f2c73f,60px 57px #f2c73f,61px 57px #f2c73f,102px 57px #e0a800,103px 57px #e0a800,104px 57px #e0a800,105px 57px #e0a800,106px 57px #e0a800,16px 58px,18px 58px,20px 58px,22px 58px,24px 58px,26px 58px,28px 58px,30px 58px,32px 58px,34px 58px,36px 58px,40px 58px,42px 58px #fdf1c8,44px 58px #fdf1c8,46px 58px #f2c73f,47px 58px #f2c73f,48px 58px #f2c73f,49px 58px #f2c73f,50px 58px #f2c73f,52px 58px #f2c73f,54px 58px #f2c73f,56px 58px #f2c73f,57px 58px #f2c73f,58px 58px #f2c73f,59px 58px #f2c73f,66px 58px #fdf1c8,70px 58px #fdf1c8,74px 58px #fdf1c8,78px 58px #fdf1c8,100px 58px #e0a800,101px 58px #e0a800,102px 58px #e0a800,104px 58px #e0a800,105px 58px #e0a800,106px 58px #e0a800,107px 58px #e0a800,108px 58px #e0a800,109px 58px #e0a800,110px 58px #e0a800,17px 59px,19px 59px,21px 59px,23px 59px,25px 59px,27px 59px,29px 59px,31px 59px,33px 59px,35px 59px,37px 59px,39px 59px,41px 59px,43px 59px #fdf1c8,47px 59px #f2c73f,48px 59px #f2c73f,49px 59px #f2c73f,50px 59px #f2c73f,51px 59px #f2c73f,52px 59px #f2c73f,53px 59px #f2c73f,54px 59px #f2c73f,55px 59px #f2c73f,56px 59px #f2c73f,99px 59px #e0a800,100px 59px #e0a800,101px 59px #e0a800,102px 59px #e0a800,103px 59px #e0a800,104px 59px #e0a800,105px 59px #e0a800,106px 59px #e0a800,107px 59px #e0a800,108px 59px #e0a800,109px 59px #e0a800,110px 59px #e0a800,16px 60px,18px 60px,20px 60px,22px 60px,24px 60px,26px 60px,28px 60px,30px 60px,32px 60px,34px 60px,36px 60px,40px 60px,42px 60px #fdf1c8,44px 60px #fdf1c8,47px 60px #f2c73f,48px 60px #f2c73f,49px 60px #f2c73f,51px 60px #f2c73f,53px 60px #f2c73f,54px 60px #f2c73f,55px 60px #f2c73f,56px 60px #f2c73f,64px 60px #fdf1c8,68px 60px #fdf1c8,72px 60px #fdf1c8,76px 60px #fdf1c8,99px 60px #e0a800,101px 60px #e0a800,103px 60px #e0a800,104px 60px #e0a800,105px 60px #e0a800,106px 60px #e0a800,107px 60px #e0a800,109px 60px #e0a800,110px 60px #e0a800,17px 61px,19px 61px,21px 61px,23px 61px,25px 61px,27px 61px,29px 61px,31px 61px,33px 61px,35px 61px,37px 61px,39px 61px,41px 61px,43px 61px #fdf1c8,47px 61px #f2c73f,48px 61px #f2c73f,49px 61px #f2c73f,50px 61px #f2c73f,51px 61px #f2c73f,52px 61px #f2c73f,53px 61px #f2c73f,79px 61px #fdf1c8,99px 61px #e0a800,100px 61px #e0a800,101px 61px #e0a800,102px 61px #e0a800,103px 61px #e0a800,104px 61px #e0a800,105px 61px #e0a800,106px 61px #e0a800,107px 61px #e0a800,108px 61px #e0a800,109px 61px #e0a800,110px 61px #e0a800,12px 62px,16px 62px,18px 62px,20px 62px,22px 62px,24px 62px,26px 62px,28px 62px,30px 62px,32px 62px,34px 62px,36px 62px,40px 62px,42px 62px #fdf1c8,44px 62px #fdf1c8,46px 62px #f2c73f,47px 62px #f2c73f,48px 62px #f2c73f,49px 62px #f2c73f,50px 62px #f2c73f,58px 62px #fdf1c8,62px 62px #fdf1c8,66px 62px #fdf1c8,70px 62px #fdf1c8,76px 62px #fdf1c8,78px 62px #fdf1c8,80px 62px #fdf1c8,99px 62px #e0a800,100px 62px #e0a800,101px 62px #e0a800,102px 62px #e0a800,104px 62px #e0a800,106px 62px #e0a800,108px 62px #e0a800,109px 62px #e0a800,11px 63px,13px 63px,15px 63px,17px 63px,21px 63px,23px 63px,25px 63px,27px 63px,29px 63px,31px 63px,33px 63px,35px 63px,37px 63px,39px 63px,41px 63px,43px 63px #fdf1c8,99px 63px #e0a800,100px 63px #e0a800,101px 63px #e0a800,102px 63px #e0a800,103px 63px #e0a800,104px 63px #e0a800,105px 63px #e0a800,106px 63px #e0a800,107px 63px #e0a800,109px 63px #e0a800,12px 64px,14px 64px,16px 64px,20px 64px,22px 64px,24px 64px,26px 64px,28px 64px,30px 64px,32px 64px,34px 64px,36px 64px,40px 64px,42px 64px #fdf1c8,44px 64px #fdf1c8,56px 64px #fdf1c8,60px 64px #fdf1c8,64px 64px #fdf1c8,68px 64px #fdf1c8,76px 64px #fdf1c8,80px 64px #fdf1c8,99px 64px #e0a800,100px 64px #e0a800,101px 64px #e0a800,102px 64px #e0a800,103px 64px #e0a800,104px 64px #e0a800,105px 64px #e0a800,106px 64px #e0a800,107px 64px #e0a800,109px 64px #e0a800,7px 65px,11px 65px,13px 65px,15px 65px,17px 65px,21px 65px,23px 65px,25px 65px,27px 65px,29px 65px,31px 65px,33px 65px,35px 65px,37px 65px,39px 65px,41px 65px,43px 65px #fdf1c8,79px 65px #fdf1c8,88px 65px #fdf1c8,97px 65px #e0a800,98px 65px #e0a800,99px 65px #e0a800,100px 65px #e0a800,101px 65px #e0a800,102px 65px #e0a800,103px 65px #e0a800,104px 65px #e0a800,105px 65px #e0a800,106px 65px #e0a800,107px 65px #e0a800,110px 65px #e0a800,4px 66px,6px 66px,8px 66px,10px 66px,12px 66px,14px 66px,16px 66px,18px 66px,20px 66px,22px 66px,24px 66px,26px 66px,28px 66px,30px 66px,32px 66px,34px 66px,36px 66px,40px 66px,42px 66px #fdf1c8,44px 66px #fdf1c8,46px 66px #fdf1c8,50px 66px #fdf1c8,54px 66px #fdf1c8,58px 66px #fdf1c8,62px 66px #fdf1c8,66px 66px #fdf1c8,70px 66px #fdf1c8,74px 66px #fdf1c8,89px 66px #fdf1c8,90px 66px #fdf1c8,96px 66px #fdf1c8,98px 66px #e0a800,99px 66px #e0a800,100px 66px #e0a800,101px 66px #e0a800,102px 66px #e0a800,103px 66px #e0a800,104px 66px #e0a800,105px 66px #e0a800,106px 66px #e0a800,107px 66px #e0a800,108px 66px #e0a800,109px 66px #e0a800,110px 66px #e0a800,3px 67px,5px 67px,7px 67px,9px 67px,11px 67px,13px 67px,15px 67px,17px 67px,19px 67px,21px 67px,25px 67px,27px 67px,29px 67px,31px 67px,33px 67px,35px 67px,37px 67px,39px 67px,41px 67px,43px 67px #fdf1c8,91px 67px #fdf1c8,97px 67px #fdf1c8,99px 67px #e0a800,100px 67px #e0a800,101px 67px #e0a800,102px 67px #e0a800,103px 67px #e0a800,104px 67px #e0a800,105px 67px #e0a800,106px 67px #e0a800,107px 67px #e0a800,108px 67px #e0a800,109px 67px #e0a800,110px 67px #e0a800,4px 68px,6px 68px,8px 68px,10px 68px,12px 68px,14px 68px,16px 68px,18px 68px,20px 68px,24px 68px,26px 68px,28px 68px,30px 68px,32px 68px,34px 68px,36px 68px,40px 68px,42px 68px #fdf1c8,44px 68px #fdf1c8,48px 68px #fdf1c8,52px 68px #fdf1c8,56px 68px #fdf1c8,60px 68px #fdf1c8,64px 68px #fdf1c8,68px 68px #fdf1c8,72px 68px #fdf1c8,96px 68px #fdf1c8,98px 68px #e0a800,100px 68px #e0a800,101px 68px #e0a800,102px 68px #e0a800,103px 68px #e0a800,104px 68px #e0a800,105px 68px #e0a800,106px 68px #e0a800,107px 68px #e0a800,108px 68px #e0a800,109px 68px #e0a800,110px 68px #e0a800,3px 69px,5px 69px,7px 69px,9px 69px,11px 69px,13px 69px,15px 69px,17px 69px,19px 69px,21px 69px,25px 69px,27px 69px,29px 69px,31px 69px,33px 69px,35px 69px,37px 69px,39px 69px,41px 69px,43px 69px #fdf1c8,91px 69px #fdf1c8,97px 69px #e0a800,98px 69px #e0a800,99px 69px #e0a800,101px 69px #e0a800,102px 69px #e0a800,103px 69px #e0a800,104px 69px #e0a800,105px 69px #e0a800,106px 69px #e0a800,107px 69px #e0a800,108px 69px #e0a800,109px 69px #e0a800,110px 69px #e0a800,2px 70px,4px 70px,6px 70px,8px 70px,10px 70px,12px 70px,14px 70px,16px 70px,18px 70px,20px 70px,22px 70px,24px 70px,26px 70px,28px 70px,30px 70px,32px 70px,34px 70px,36px 70px,40px 70px,42px 70px #fdf1c8,44px 70px #fdf1c8,46px 70px #fdf1c8,50px 70px #fdf1c8,54px 70px #fdf1c8,58px 70px #fdf1c8,62px 70px #fdf1c8,66px 70px #fdf1c8,70px 70px #fdf1c8,72px 70px #fdf1c8,74px 70px #fdf1c8,89px 70px #fdf1c8,90px 70px #fdf1c8,99px 70px #e0a800,100px 70px #e0a800,101px 70px #e0a800,102px 70px #e0a800,103px 70px #e0a800,104px 70px #e0a800,105px 70px #e0a800,106px 70px #e0a800,107px 70px #e0a800,1px 71px,3px 71px,5px 71px,7px 71px,9px 71px,11px 71px,13px 71px,15px 71px,17px 71px,19px 71px,21px 71px,23px 71px,27px 71px,29px 71px,31px 71px,33px 71px,35px 71px,37px 71px,39px 71px,41px 71px,43px 71px #fdf1c8,69px 71px #fdf1c8,71px 71px #fdf1c8,73px 71px #fdf1c8,75px 71px #fdf1c8,0 72px,2px 72px,4px 72px,6px 72px,8px 72px,10px 72px,12px 72px,14px 72px,16px 72px,18px 72px,20px 72px,22px 72px,26px 72px,28px 72px,30px 72px,32px 72px,34px 72px,36px 72px,40px 72px,42px 72px #fdf1c8,44px 72px #fdf1c8,48px 72px #fdf1c8,52px 72px #fdf1c8,56px 72px #fdf1c8,60px 72px #fdf1c8,64px 72px #fdf1c8,68px 72px #fdf1c8,70px 72px #fdf1c8,74px 72px #fdf1c8,1px 73px,5px 73px,7px 73px,9px 73px,11px 73px,13px 73px,15px 73px,17px 73px,19px 73px,21px 73px,23px 73px,25px 73px,27px 73px,29px 73px,31px 73px,33px 73px,35px 73px,37px 73px,39px 73px,41px 73px,43px 73px #fdf1c8,67px 73px #fdf1c8,69px 73px #fdf1c8,71px 73px #fdf1c8,76px 73px #fdf1c8,84px 73px #fdf1c8,4px 74px,6px 74px,8px 74px,10px 74px,12px 74px,14px 74px,16px 74px,18px 74px,20px 74px,22px 74px,24px 74px,26px 74px,28px 74px,30px 74px,32px 74px,34px 74px,36px 74px,40px 74px,42px 74px #fdf1c8,44px 74px #fdf1c8,46px 74px #fdf1c8,50px 74px #fdf1c8,54px 74px #fdf1c8,58px 74px #fdf1c8,62px 74px #fdf1c8,64px 74px #fdf1c8,66px 74px #fdf1c8,68px 74px #fdf1c8,70px 74px #fdf1c8,83px 74px #fdf1c8,3px 75px,5px 75px,7px 75px,9px 75px,11px 75px,13px 75px,15px 75px,17px 75px,19px 75px,21px 75px,23px 75px,25px 75px,27px 75px,29px 75px,31px 75px,33px 75px,35px 75px,37px 75px,39px 75px,41px 75px,43px 75px #fdf1c8,65px 75px #fdf1c8,67px 75px #fdf1c8,4px 76px,6px 76px,8px 76px,10px 76px,12px 76px,14px 76px,16px 76px,18px 76px,20px 76px,22px 76px,24px 76px,26px 76px,28px 76px,30px 76px,32px 76px,34px 76px,36px 76px,40px 76px,42px 76px #fdf1c8,44px 76px #fdf1c8,48px 76px #fdf1c8,52px 76px #fdf1c8,56px 76px #fdf1c8,60px 76px #fdf1c8,62px 76px #fdf1c8,64px 76px #fdf1c8,68px 76px #fdf1c8,70px 76px #fdf1c8,5px 77px,9px 77px,11px 77px,13px 77px,15px 77px,17px 77px,19px 77px,21px 77px,23px 77px,25px 77px,27px 77px,29px 77px,31px 77px,33px 77px,35px 77px,37px 77px,39px 77px,41px 77px,43px 77px #fdf1c8,59px 77px #fdf1c8,61px 77px #fdf1c8,63px 77px #fdf1c8,69px 77px #fdf1c8,72px 77px #fdf1c8,8px 78px,10px 78px,12px 78px,14px 78px,16px 78px,18px 78px,20px 78px,22px 78px,24px 78px,26px 78px,28px 78px,30px 78px,32px 78px,34px 78px,36px 78px,40px 78px,42px 78px #fdf1c8,44px 78px #fdf1c8,46px 78px #fdf1c8,50px 78px #fdf1c8,54px 78px #fdf1c8,60px 78px #fdf1c8,62px 78px #fdf1c8,7px 79px,9px 79px,11px 79px,13px 79px,15px 79px,17px 79px,19px 79px,21px 79px,23px 79px,25px 79px,27px 79px,29px 79px,31px 79px,33px 79px,35px 79px,39px 79px,41px 79px,43px 79px #fdf1c8,59px 79px #fdf1c8,65px 79px #fdf1c8,8px 80px,10px 80px,12px 80px,14px 80px,16px 80px,18px 80px,20px 80px,22px 80px,24px 80px,26px 80px,28px 80px,30px 80px,32px 80px,34px 80px,40px 80px,42px 80px #fdf1c8,44px 80px #fdf1c8,48px 80px #fdf1c8,52px 80px #fdf1c8,54px 80px #fdf1c8,56px 80px #fdf1c8,60px 80px #fdf1c8,62px 80px #fdf1c8,64px 80px #fdf1c8,72px 80px #fdf1c8,102px 80px #fdf1c8,9px 81px,13px 81px,15px 81px,17px 81px,19px 81px,21px 81px,23px 81px,25px 81px,27px 81px,29px 81px,31px 81px,33px 81px,35px 81px,39px 81px,41px 81px,43px 81px #fdf1c8,51px 81px #fdf1c8,53px 81px #fdf1c8,61px 81px #fdf1c8,88px 81px #fdf1c8,103px 81px #fdf1c8,105px 81px #fdf1c8,12px 82px,14px 82px,16px 82px,18px 82px,20px 82px,22px 82px,24px 82px,26px 82px,28px 82px,30px 82px,32px 82px,34px 82px,38px 82px,40px 82px,42px 82px #fdf1c8,44px 82px #fdf1c8,46px 82px #fdf1c8,50px 82px #fdf1c8,52px 82px #fdf1c8,54px 82px #fdf1c8,104px 82px #fdf1c8,106px 82px #fdf1c8,11px 83px,13px 83px,15px 83px,17px 83px,19px 83px,21px 83px,23px 83px,25px 83px,27px 83px,29px 83px,31px 83px,33px 83px,37px 83px,39px 83px,41px 83px,43px 83px #fdf1c8,49px 83px #fdf1c8,51px 83px #fdf1c8,57px 83px #fdf1c8,93px 83px #fdf1c8,105px 83px #fdf1c8,107px 83px #fdf1c8,12px 84px,16px 84px,18px 84px,20px 84px,22px 84px,24px 84px,26px 84px,28px 84px,30px 84px,32px 84px,34px 84px,38px 84px,40px 84px,42px 84px #fdf1c8,44px 84px #fdf1c8,46px 84px #fdf1c8,48px 84px #fdf1c8,52px 84px #fdf1c8,54px 84px #fdf1c8,56px 84px #fdf1c8,92px 84px #fdf1c8,108px 84px #fdf1c8,17px 85px,19px 85px,21px 85px,23px 85px,25px 85px,27px 85px,29px 85px,31px 85px,33px 85px,37px 85px,39px 85px,41px 85px,43px 85px #fdf1c8,45px 85px #fdf1c8,51px 85px #fdf1c8,53px 85px #fdf1c8,74px 85px #fdf1c8,78px 85px #fdf1c8,93px 85px #fdf1c8,16px 86px,18px 86px,20px 86px,22px 86px,24px 86px,26px 86px,28px 86px,30px 86px,32px 86px,34px 86px,38px 86px,40px 86px,42px 86px #fdf1c8,44px 86px #fdf1c8,46px 86px #fdf1c8,50px 86px #fdf1c8,73px 86px #fdf1c8,79px 86px #fdf1c8,92px 86px #fdf1c8,94px 86px #fdf1c8,96px 86px #fdf1c8,100px 86px #fdf1c8,15px 87px,17px 87px,19px 87px,21px 87px,23px 87px,25px 87px,27px 87px,29px 87px,31px 87px,33px 87px,37px 87px,39px 87px,41px 87px,43px 87px #fdf1c8,49px 87px #fdf1c8,64px 87px #fdf1c8,72px 87px #fdf1c8,79px 87px #fdf1c8,93px 87px #fdf1c8,95px 87px #fdf1c8,101px 87px #fdf1c8,16px 88px #fdf1c8,20px 88px #fdf1c8,22px 88px #fdf1c8,24px 88px #fdf1c8,26px 88px #fdf1c8,28px 88px #fdf1c8,30px 88px #fdf1c8,32px 88px #fdf1c8,34px 88px #fdf1c8,36px 88px #fdf1c8,38px 88px #fdf1c8,40px 88px #fdf1c8,44px 88px #fdf1c8,47px 88px #fdf1c8,48px 88px #fdf1c8,65px 88px #fdf1c8,69px 88px #fdf1c8,71px 88px #fdf1c8,80px 88px #fdf1c8,94px 88px #fdf1c8,96px 88px #fdf1c8,98px 88px #fdf1c8,107px 88px #fdf1c8,25px 89px #fdf1c8,27px 89px #fdf1c8,29px 89px #fdf1c8,31px 89px #fdf1c8,33px 89px #fdf1c8,35px 89px #fdf1c8,37px 89px #fdf1c8,39px 89px #fdf1c8,43px 89px #fdf1c8,46px 89px #fdf1c8,68px 89px #fdf1c8,73px 89px #a07c14,74px 89px #a07c14,75px 89px #a07c14,81px 89px #fdf1c8,82px 89px #fdf1c8,91px 89px #fdf1c8,93px 89px #fdf1c8,95px 89px #fdf1c8,97px 89px #fdf1c8,99px 89px #fdf1c8,101px 89px #fdf1c8,106px 89px #fdf1c8,26px 90px #fdf1c8,28px 90px #fdf1c8,30px 90px #fdf1c8,32px 90px #fdf1c8,34px 90px #fdf1c8,36px 90px #fdf1c8,64px 90px #fdf1c8,70px 90px #a07c14,72px 90px #a07c14,74px 90px #a07c14,75px 90px #a07c14,76px 90px #a07c14,78px 90px #a07c14,83px 90px #fdf1c8,92px 90px #fdf1c8,94px 90px #fdf1c8,96px 90px #fdf1c8,100px 90px #fdf1c8,102px 90px #fdf1c8,64px 91px #fdf1c8,70px 91px #a07c14,71px 91px #a07c14,72px 91px #a07c14,73px 91px #a07c14,74px 91px #a07c14,75px 91px #a07c14,76px 91px #a07c14,77px 91px #a07c14,78px 91px #a07c14,79px 91px #a07c14,83px 91px #fdf1c8,101px 91px #fdf1c8,61px 92px #fdf1c8,63px 92px #fdf1c8,69px 92px #a07c14,71px 92px #a07c14,73px 92px #a07c14,75px 92px #a07c14,77px 92px #a07c14,79px 92px #a07c14,84px 92px #fdf1c8,58px 93px #fdf1c8,60px 93px #fdf1c8,65px 93px #a07c14,66px 93px #a07c14,67px 93px #a07c14,68px 93px #a07c14,69px 93px #a07c14,70px 93px #a07c14,71px 93px #a07c14,72px 93px #a07c14,73px 93px #a07c14,74px 93px #a07c14,75px 93px #a07c14,76px 93px #a07c14,77px 93px #a07c14,78px 93px #a07c14,79px 93px #a07c14,80px 93px #a07c14,81px 93px #a07c14,82px 93px #a07c14,85px 93px #fdf1c8,86px 93px #fdf1c8,57px 94px #fdf1c8,62px 94px #a07c14,64px 94px #a07c14,66px 94px #a07c14,68px 94px #a07c14,70px 94px #a07c14,71px 94px #a07c14,72px 94px #a07c14,74px 94px #a07c14,75px 94px #a07c14,76px 94px #a07c14,78px 94px #a07c14,80px 94px #a07c14,82px 94px #a07c14,87px 94px #fdf1c8,55px 95px #fdf1c8,62px 95px #a07c14,63px 95px #a07c14,64px 95px #a07c14,65px 95px #a07c14,66px 95px #a07c14,67px 95px #a07c14,68px 95px #a07c14,69px 95px #a07c14,70px 95px #a07c14,71px 95px #a07c14,72px 95px #a07c14,73px 95px #a07c14,74px 95px #a07c14,75px 95px #a07c14,76px 95px #a07c14,77px 95px #a07c14,78px 95px #a07c14,79px 95px #a07c14,80px 95px #a07c14,81px 95px #a07c14,82px 95px #a07c14,87px 95px #fdf1c8,53px 96px #fdf1c8,54px 96px #fdf1c8,61px 96px #a07c14,63px 96px #a07c14,65px 96px #a07c14,67px 96px #a07c14,69px 96px #a07c14,71px 96px #a07c14,72px 96px #a07c14,73px 96px #a07c14,75px 96px #a07c14,77px 96px #a07c14,79px 96px #a07c14,80px 96px #a07c14,81px 96px #a07c14,82px 96px #a07c14,83px 96px #a07c14,88px 96px #fdf1c8,50px 97px #fdf1c8,52px 97px #fdf1c8,57px 97px #a07c14,58px 97px #a07c14,59px 97px #a07c14,60px 97px #a07c14,61px 97px #a07c14,62px 97px #a07c14,63px 97px #a07c14,64px 97px #a07c14,65px 97px #a07c14,66px 97px #a07c14,67px 97px #a07c14,68px 97px #a07c14,69px 97px #a07c14,70px 97px #a07c14,71px 97px #a07c14,72px 97px #a07c14,73px 97px #a07c14,74px 97px #a07c14,75px 97px #a07c14,76px 97px #a07c14,77px 97px #a07c14,78px 97px #a07c14,79px 97px #a07c14,80px 97px #a07c14,81px 97px #a07c14,82px 97px #a07c14,83px 97px #a07c14,89px 97px #fdf1c8,90px 97px #fdf1c8,49px 98px #fdf1c8,54px 98px #a07c14,55px 98px #a07c14,56px 98px #a07c14,58px 98px #a07c14,60px 98px #a07c14,62px 98px #a07c14,64px 98px #a07c14,66px 98px #a07c14,67px 98px #a07c14,68px 98px #a07c14,70px 98px #a07c14,72px 98px #a07c14,73px 98px #a07c14,74px 98px #a07c14,75px 98px #a07c14,76px 98px #a07c14,78px 98px #a07c14,79px 98px #a07c14,80px 98px #a07c14,81px 98px #a07c14,82px 98px #a07c14,83px 98px #a07c14,91px 98px #fdf1c8,47px 99px #fdf1c8,54px 99px #a07c14,55px 99px #a07c14,56px 99px #a07c14,57px 99px #a07c14,58px 99px #a07c14,59px 99px #a07c14,60px 99px #a07c14,61px 99px #a07c14,62px 99px #a07c14,63px 99px #a07c14,64px 99px #a07c14,65px 99px #a07c14,66px 99px #a07c14,67px 99px #a07c14,68px 99px #a07c14,69px 99px #a07c14,70px 99px #a07c14,71px 99px #a07c14,72px 99px #a07c14,73px 99px #a07c14,74px 99px #a07c14,75px 99px #a07c14,76px 99px #a07c14,77px 99px #a07c14,78px 99px #a07c14,79px 99px #a07c14,80px 99px #a07c14,81px 99px #a07c14,82px 99px #a07c14,83px 99px #a07c14,45px 100px #fdf1c8,46px 100px #fdf1c8,51px 100px #a07c14,53px 100px #a07c14,55px 100px #a07c14,57px 100px #a07c14,58px 100px #a07c14,59px 100px #a07c14,61px 100px #a07c14,63px 100px #a07c14,64px 100px #a07c14,65px 100px #a07c14,67px 100px #a07c14,69px 100px #a07c14,71px 100px #a07c14,73px 100px #a07c14,75px 100px #a07c14,77px 100px #a07c14,79px 100px #a07c14,80px 100px #a07c14,81px 100px #a07c14,82px 100px #a07c14,41px 101px #fdf1c8,44px 101px #fdf1c8,49px 101px #a07c14,50px 101px #a07c14,51px 101px #a07c14,52px 101px #a07c14,53px 101px #a07c14,54px 101px #a07c14,55px 101px #a07c14,56px 101px #a07c14,57px 101px #a07c14,58px 101px #a07c14,59px 101px #a07c14,60px 101px #a07c14,61px 101px #a07c14,62px 101px #a07c14,63px 101px #a07c14,64px 101px #a07c14,65px 101px #a07c14,66px 101px #a07c14,67px 101px #a07c14,68px 101px #a07c14,69px 101px #a07c14,70px 101px #a07c14,71px 101px #a07c14,72px 101px #a07c14,73px 101px #a07c14,74px 101px #a07c14,75px 101px #a07c14,76px 101px #a07c14,77px 101px #a07c14,78px 101px #a07c14,79px 101px #a07c14,40px 102px #fdf1c8,49px 102px #a07c14,50px 102px #a07c14,52px 102px #a07c14,54px 102px #a07c14,56px 102px #a07c14,58px 102px #a07c14,60px 102px #a07c14,61px 102px #a07c14,62px 102px #a07c14,64px 102px #a07c14,65px 102px #a07c14,66px 102px #a07c14,67px 102px #a07c14,68px 102px #a07c14,70px 102px #a07c14,72px 102px #a07c14,73px 102px #a07c14,74px 102px #a07c14,75px 102px #a07c14,76px 102px #a07c14,86px 102px #fdf1c8,41px 103px #fdf1c8,49px 103px #a07c14,50px 103px #a07c14,51px 103px #a07c14,52px 103px #a07c14,53px 103px #a07c14,54px 103px #a07c14,55px 103px #a07c14,56px 103px #a07c14,57px 103px #a07c14,58px 103px #a07c14,59px 103px #a07c14,60px 103px #a07c14,61px 103px #a07c14,62px 103px #a07c14,63px 103px #a07c14,64px 103px #a07c14,65px 103px #a07c14,66px 103px #a07c14,67px 103px #a07c14,68px 103px #a07c14,69px 103px #a07c14,70px 103px #a07c14,71px 103px #a07c14,72px 103px #a07c14,73px 103px #a07c14,74px 103px #a07c14,75px 103px #a07c14,76px 103px #a07c14,89px 103px #fdf1c8,40px 104px #fdf1c8,42px 104px #fdf1c8,50px 104px #a07c14,51px 104px #a07c14,52px 104px #a07c14,53px 104px #a07c14,55px 104px #a07c14,57px 104px #a07c14,59px 104px #a07c14,61px 104px #a07c14,62px 104px #a07c14,63px 104px #a07c14,64px 104px #a07c14,65px 104px #a07c14,66px 104px #a07c14,67px 104px #a07c14,69px 104px #a07c14,70px 104px #a07c14,71px 104px #a07c14,72px 104px #a07c14,73px 104px #a07c14,84px 104px #fdf1c8,87px 104px #fdf1c8,88px 104px #fdf1c8,39px 105px #fdf1c8,41px 105px #fdf1c8,43px 105px #fdf1c8,51px 105px #a07c14,52px 105px #a07c14,53px 105px #a07c14,54px 105px #a07c14,55px 105px #a07c14,56px 105px #a07c14,57px 105px #a07c14,58px 105px #a07c14,59px 105px #a07c14,60px 105px #a07c14,61px 105px #a07c14,62px 105px #a07c14,63px 105px #a07c14,64px 105px #a07c14,65px 105px #a07c14,66px 105px #a07c14,67px 105px #a07c14,68px 105px #a07c14,69px 105px #a07c14,70px 105px #a07c14,71px 105px #a07c14,38px 106px #fdf1c8,40px 106px #fdf1c8,42px 106px #fdf1c8,44px 106px #fdf1c8,51px 106px #a07c14,52px 106px #a07c14,54px 106px #a07c14,55px 106px #a07c14,56px 106px #a07c14,58px 106px #a07c14,60px 106px #a07c14,61px 106px #a07c14,62px 106px #a07c14,64px 106px #a07c14,66px 106px #a07c14,68px 106px #a07c14,69px 106px #a07c14,70px 106px #a07c14,71px 106px #a07c14,82px 106px #fdf1c8,84px 106px #fdf1c8,39px 107px #fdf1c8,45px 107px #fdf1c8,53px 107px #a07c14,54px 107px #a07c14,55px 107px #a07c14,56px 107px #a07c14,57px 107px #a07c14,58px 107px #a07c14,59px 107px #a07c14,60px 107px #a07c14,61px 107px #a07c14,62px 107px #a07c14,63px 107px #a07c14,64px 107px #a07c14,65px 107px #a07c14,66px 107px #a07c14,67px 107px #a07c14,68px 107px #a07c14,81px 107px #fdf1c8,83px 107px #fdf1c8,44px 108px #fdf1c8,46px 108px #fdf1c8,54px 108px #a07c14,55px 108px #a07c14,56px 108px #a07c14,57px 108px #a07c14,59px 108px #a07c14,61px 108px #a07c14,62px 108px #a07c14,63px 108px #a07c14,64px 108px #a07c14,65px 108px #a07c14,76px 108px #fdf1c8,79px 108px #fdf1c8,80px 108px #fdf1c8,45px 109px #fdf1c8,47px 109px #fdf1c8,55px 109px #a07c14,56px 109px #a07c14,57px 109px #a07c14,58px 109px #a07c14,59px 109px #a07c14,60px 109px #a07c14,61px 109px #a07c14,62px 109px #a07c14,63px 109px #a07c14,42px 110px #fdf1c8,48px 110px #fdf1c8,55px 110px #a07c14,56px 110px #a07c14,57px 110px #a07c14,58px 110px #a07c14,59px 110px #a07c14,60px 110px #a07c14,61px 110px #a07c14,62px 110px #a07c14,63px 110px #a07c14,74px 110px #fdf1c8,76px 110px #fdf1c8,43px 111px #fdf1c8,49px 111px #fdf1c8,58px 111px #a07c14,59px 111px #a07c14,60px 111px #a07c14,73px 111px #fdf1c8,75px 111px #fdf1c8,48px 112px #fdf1c8,50px 112px #fdf1c8,68px 112px #fdf1c8,70px 112px #fdf1c8,72px 112px #fdf1c8,49px 113px #fdf1c8,51px 113px #fdf1c8,69px 113px #fdf1c8,46px 114px #fdf1c8,52px 114px #fdf1c8,66px 114px #fdf1c8,68px 114px #fdf1c8,47px 115px #fdf1c8,53px 115px #fdf1c8,65px 115px #fdf1c8,67px 115px #fdf1c8,52px 116px #fdf1c8,54px 116px #fdf1c8,60px 116px #fdf1c8,62px 116px #fdf1c8,64px 116px #fdf1c8,53px 117px #fdf1c8,61px 117px #fdf1c8,50px 118px #fdf1c8,58px 118px #fdf1c8,60px 118px #fdf1c8,51px 119px #fdf1c8 !important;
}

#outer#outer#outer#outer #header .heading:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  top: 0 !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  color: #3a2a05 !important;
  box-shadow: 57px 0,58px 0,59px 0,60px 0,54px 1px,55px 1px,63px 1px,52px 3px,46px 5px,47px 5px,67px 5px,44px 7px,38px 9px,39px 9px,71px 9px,36px 11px,33px 12px,30px 13px,75px 13px,28px 15px,24px 16px,25px 16px,78px 16px,20px 19px,21px 19px,22px 19px,79px 19px,19px 20px,20px 20px,79px 20px,79px 21px,79px 22px,16px 23px,79px 23px,15px 24px,16px 24px,79px 24px,15px 25px,79px 25px,15px 26px,79px 26px,15px 27px,79px 27px,15px 28px,73px 28px,75px 28px,79px 28px,15px 29px,73px 29px,74px 29px,75px 29px,79px 29px,15px 30px,79px 30px,15px 31px,79px 31px,15px 32px,79px 32px,15px 33px,79px 33px,15px 34px,79px 34px,15px 35px,79px 35px,15px 36px,79px 36px,15px 37px,38px 37px,79px 37px,15px 38px,38px 38px,79px 38px,15px 39px,38px 39px,79px 39px,15px 40px,61px 40px,62px 40px,63px 40px,79px 40px,15px 41px,38px 41px,61px 41px,62px 41px,63px 41px,79px 41px,15px 42px,38px 42px,60px 42px,61px 42px,62px 42px,79px 42px,15px 43px,38px 43px,60px 43px,61px 43px,62px 43px,79px 43px,15px 44px,79px 44px,15px 45px,38px 45px,79px 45px,15px 46px,38px 46px,79px 46px,15px 47px,38px 47px,79px 47px,15px 48px,79px 48px,15px 49px,38px 49px,79px 49px,15px 50px,38px 50px,79px 50px,15px 51px,38px 51px,79px 51px,15px 52px,79px 52px,15px 53px,38px 53px,79px 53px,15px 54px,38px 54px,79px 54px,15px 55px,38px 55px,79px 55px,15px 56px,79px 56px,15px 57px,38px 57px,79px 57px,15px 58px,38px 58px,79px 58px,15px 59px,38px 59px,79px 59px,15px 60px,79px 60px,14px 61px,15px 61px,38px 61px,13px 62px,14px 62px,38px 62px,73px 62px,74px 62px,75px 62px,81px 62px,82px 62px,83px 62px,9px 63px,10px 63px,18px 63px,19px 63px,38px 63px,70px 63px,71px 63px,72px 63px,73px 63px,81px 63px,83px 63px,84px 63px,85px 63px,86px 63px,87px 63px,9px 64px,10px 64px,19px 64px,70px 64px,71px 64px,72px 64px,73px 64px,81px 64px,82px 64px,83px 64px,84px 64px,85px 64px,86px 64px,87px 64px,8px 65px,9px 65px,18px 65px,19px 65px,38px 65px,68px 65px,69px 65px,70px 65px,71px 65px,5px 66px,38px 66px,67px 66px,68px 66px,78px 66px,79px 66px,1px 67px,2px 67px,22px 67px,23px 67px,38px 67px,78px 67px,96px 67px,1px 68px,2px 68px,23px 68px,76px 68px,77px 68px,78px 68px,91px 68px,0 69px,1px 69px,22px 69px,23px 69px,38px 69px,74px 69px,75px 69px,76px 69px,0 70px,19px 70px,38px 70px,76px 70px,0 71px,24px 71px,25px 71px,38px 71px,76px 71px,87px 71px,88px 71px,25px 72px,69px 72px,72px 72px,73px 72px,76px 72px,87px 72px,88px 72px,2px 73px,3px 73px,38px 73px,66px 73px,72px 73px,73px 73px,3px 74px,38px 74px,72px 74px,74px 74px,75px 74px,38px 75px,64px 75px,72px 75px,73px 75px,74px 75px,75px 75px,83px 75px,61px 76px,71px 76px,72px 76px,83px 76px,84px 76px,85px 76px,86px 76px,6px 77px,7px 77px,38px 77px,58px 77px,84px 77px,85px 77px,86px 77px,7px 78px,38px 78px,55px 78px,56px 78px,57px 78px,58px 78px,66px 78px,67px 78px,68px 78px,87px 78px,88px 78px,97px 78px,98px 78px,37px 79px,38px 79px,55px 79px,56px 79px,57px 79px,66px 79px,67px 79px,68px 79px,87px 79px,88px 79px,97px 79px,98px 79px,36px 80px,37px 80px,38px 80px,53px 80px,63px 80px,88px 80px,96px 80px,97px 80px,99px 80px,100px 80px,101px 80px,10px 81px,11px 81px,36px 81px,37px 81px,38px 81px,50px 81px,60px 81px,69px 81px,70px 81px,71px 81px,72px 81px,95px 81px,96px 81px,97px 81px,98px 81px,99px 81px,104px 81px,11px 82px,36px 82px,47px 82px,48px 82px,58px 82px,59px 82px,66px 82px,67px 82px,68px 82px,69px 82px,89px 82px,90px 82px,91px 82px,93px 82px,94px 82px,95px 82px,96px 82px,98px 82px,99px 82px,107px 82px,35px 83px,36px 83px,47px 83px,48px 83px,58px 83px,59px 83px,66px 83px,67px 83px,68px 83px,69px 83px,89px 83px,90px 83px,91px 83px,95px 83px,96px 83px,97px 83px,98px 83px,99px 83px,13px 84px,14px 84px,35px 84px,45px 84px,55px 84px,65px 84px,66px 84px,67px 84px,68px 84px,91px 84px,95px 84px,96px 84px,97px 84px,98px 84px,109px 84px,14px 85px,15px 85px,35px 85px,36px 85px,42px 85px,52px 85px,64px 85px,65px 85px,75px 85px,76px 85px,77px 85px,91px 85px,109px 85px,15px 86px,35px 86px,36px 86px,64px 86px,72px 86px,91px 86px,109px 86px,35px 87px,36px 87px,50px 87px,91px 87px,109px 87px,17px 88px,18px 88px,70px 88px,91px 88px,92px 88px,93px 88px,108px 88px,109px 88px,18px 89px,19px 89px,20px 89px,21px 89px,22px 89px,23px 89px,24px 89px,44px 89px,45px 89px,65px 89px,66px 89px,67px 89px,38px 90px,39px 90px,40px 90px,41px 90px,42px 90px,97px 90px,98px 90px,99px 90px,106px 90px,26px 91px,27px 91px,28px 91px,29px 91px,30px 91px,31px 91px,32px 91px,33px 91px,34px 91px,35px 91px,36px 91px,37px 91px,38px 91px,39px 91px,40px 91px,41px 91px,42px 91px,92px 91px,93px 91px,94px 91px,95px 91px,97px 91px,98px 91px,99px 91px,103px 91px,104px 91px,105px 91px,106px 91px,62px 92px,95px 92px,96px 92px,97px 92px,98px 92px,99px 92px,100px 92px,101px 92px,102px 92px,103px 92px,59px 93px,55px 94px,56px 94px,51px 97px,47px 98px,48px 98px,91px 99px,91px 100px,42px 101px,43px 101px,91px 101px,38px 102px,39px 102px,90px 102px,91px 102px,38px 103px,39px 103px,90px 103px,91px 103px,38px 104px,38px 105px,85px 105px,86px 105px,85px 106px,86px 106px,40px 107px,41px 107px,42px 107px,43px 107px,82px 107px,41px 108px,42px 108px,43px 108px,42px 109px,43px 109px,77px 109px,78px 109px,44px 110px,45px 110px,46px 110px,77px 110px,78px 110px,44px 111px,45px 111px,46px 111px,47px 111px,74px 111px,45px 112px,46px 112px,47px 112px,71px 112px,46px 113px,47px 113px,48px 114px,49px 114px,50px 114px,69px 114px,48px 115px,49px 115px,50px 115px,51px 115px,66px 115px,49px 116px,50px 116px,51px 116px,63px 116px,50px 117px,51px 117px,52px 118px,53px 118px,54px 118px,61px 118px,52px 119px,53px 119px,54px 119px,55px 119px,56px 119px,57px 119px,58px 119px,59px 119px !important;
}