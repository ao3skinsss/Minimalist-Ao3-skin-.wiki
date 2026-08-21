```css

body {
  background: #eef1f5;
  color: #26303f;
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, "Bookman Old Style", Georgia, serif;
}
html,
#outer,
#outer .wrapper {
  background: #eef1f5 !important;
}
.wrapper {
  box-shadow: none;
}
h1,
h2,
h3 {
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif;
  font-weight: normal;
  color: #4a6180;
}
h4,
h5,
h6,
.heading {
  color: #26303f;
}
a,
a:link,
a:visited {
  color: #3f6ea3;
  text-decoration: none;
}
a:hover,
a:focus {
  color: #4a6180;
  text-decoration: none;
  text-shadow: 0 0 12px rgba(74, 97, 128, 0.55);
}
#header {
  position: relative;
  padding: 0.25em 0 0;
}
#header:before {
  content: "";
  display: block;
  width: 284px;
  height: 12px;
  margin: 0 auto 0.45em;
  background: radial-gradient(circle 6px at 4.3px 6px, #eef1f5 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 36px 6px, #eef1f5 5.6px, transparent 6.1px),
    radial-gradient(circle 12px at 62.2px 6px, #eef1f5 11.6px, transparent 12.1px),
    radial-gradient(circle 6px at 100px 6px, #eef1f5 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 184px 6px, #eef1f5 5.6px, transparent 6.1px),
    radial-gradient(circle 12px at 221.8px 6px, #eef1f5 11.6px, transparent 12.1px),
    radial-gradient(circle 6px at 248px 6px, #eef1f5 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 279.7px 6px, #eef1f5 5.6px, transparent 6.1px),
    radial-gradient(circle 6px at 6px 6px, rgba(74, 97, 128, 0.72) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 40px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 74px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 108px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 142px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 176px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 210px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 244px 6px, rgba(74, 97, 128, 0.55) 5.4px, transparent 5.9px),
    radial-gradient(circle 6px at 278px 6px, rgba(74, 97, 128, 0.72) 5.4px, transparent 5.9px);
  background-repeat: no-repeat;
  background-color: #eef1f5;
}
#header .logo,
#header img.logo,
#header .heading sup {
  display: none;
}
#header .heading {
  position: relative;
  float: none;
  overflow: hidden;
  text-align: center;
  margin: 0 auto;
  padding: 96px 0 18px;
}
#header .heading:before {
  content: "";
  position: absolute;
  left: 50%;
  bottom: -222px;
  width: 360px;
  height: 360px;
  margin-left: -180px;
  border-radius: 50%;
  opacity: 0.45;
  box-shadow: 0 0 20px 3px rgba(196, 210, 228, 0.9);
  background: radial-gradient(circle 180px at 180px 180px, rgba(238, 241, 245, 0) 156px, rgba(238, 241, 245, 0.3) 170px, rgba(238, 241, 245, 0.72) 180px),
    radial-gradient(circle 180px at 180px 180px, transparent 40px, rgba(70, 101, 162, 0.01) 100px, rgba(70, 101, 162, 0.0275) 136px, rgba(70, 101, 162, 0.055) 158px, rgba(70, 101, 162, 0.04) 172px, rgba(70, 101, 162, 0.015) 180px),
    radial-gradient(circle 196px at 124px 92px, rgba(253, 255, 255, 0.48) 0px, rgba(253, 255, 255, 0.272) 62px, rgba(253, 255, 255, 0.096) 130px, rgba(253, 255, 255, 0) 196px),
    radial-gradient(circle 320px at 118px 84px, rgba(252, 254, 255, 0.176) 0px, rgba(252, 254, 255, 0.048) 110px, rgba(126, 146, 172, 0) 176px, rgba(79, 111, 175, 0.048) 250px, rgba(75, 107, 169, 0.084) 320px),
    radial-gradient(circle 300px at 306px 44px, rgba(75, 107, 169, 0.052) 0px, rgba(75, 107, 169, 0.022) 140px, rgba(75, 107, 169, 0) 300px),
    radial-gradient(circle 180px at 180px 180px, transparent 122.4px, rgba(70, 95, 130, 0.14) 154.8px, rgba(70, 95, 130, 0.34) 177.3px, transparent 180px),
    radial-gradient(circle 306px at 129.6px 97.2px, #e0e8f2 0px, #d6e0ec 134.6px, #c0cdde 226.4px, #aabace 281.5px, #a1b2c8 306px);
  background-repeat: no-repeat;
}
#header .heading:after {
  content: "";
  position: absolute;
  left: 50%;
  bottom: -222px;
  width: 360px;
  height: 360px;
  margin-left: -180px;
  border-radius: 50%;
  opacity: 0.27;
  background: radial-gradient(circle 214px at 120px 88px, rgba(252, 254, 255, 0.92) 0px, rgba(252, 254, 255, 0.62) 76px, rgba(252, 254, 255, 0.24) 148px, rgba(252, 254, 255, 0) 214px),
    radial-gradient(circle 6.4px at 217.9px 15.2px, rgba(108, 130, 158, 0.682) 1.6px, rgba(108, 130, 158, 0.307) 2.7px, rgba(108, 130, 158, 0.082) 4.5px, transparent 6.4px),
    radial-gradient(circle 8.6px at 75px 252.2px, rgba(108, 130, 158, 0.682) 2.2px, rgba(108, 130, 158, 0.307) 3.6px, rgba(108, 130, 158, 0.082) 6.1px, transparent 8.6px),
    radial-gradient(circle 4.4px at 201.6px 97px, rgba(252, 254, 255, 0.341) 1.3px, rgba(252, 254, 255, 0.153) 2.2px, rgba(252, 254, 255, 0.041) 3.3px, transparent 4.4px),
    radial-gradient(circle 6.5px at 104.5px 217.1px, rgba(108, 130, 158, 0.491) 1.6px, rgba(108, 130, 158, 0.221) 2.7px, rgba(108, 130, 158, 0.059) 4.6px, transparent 6.5px),
    radial-gradient(circle 7.6px at 302.4px 205.7px, rgba(108, 130, 158, 0.669) 1.9px, rgba(108, 130, 158, 0.301) 3.2px, rgba(108, 130, 158, 0.08) 5.4px, transparent 7.6px),
    radial-gradient(circle 2px at 287.9px 57px, rgba(252, 254, 255, 0.314) 0.6px, rgba(252, 254, 255, 0.141) 1px, rgba(252, 254, 255, 0.038) 1.5px, transparent 2px),
    radial-gradient(circle 5.3px at 327.6px 253.7px, rgba(108, 130, 158, 0.322) 1.3px, rgba(108, 130, 158, 0.145) 2.2px, rgba(108, 130, 158, 0.039) 3.8px, transparent 5.3px),
    radial-gradient(circle 2.5px at 259.9px 242.9px, rgba(252, 254, 255, 0.492) 0.7px, rgba(252, 254, 255, 0.221) 1.2px, rgba(252, 254, 255, 0.059) 1.8px, transparent 2.5px),
    radial-gradient(circle 4.6px at 135.6px 171px, rgba(252, 254, 255, 0.63) 1.4px, rgba(252, 254, 255, 0.284) 2.3px, rgba(252, 254, 255, 0.076) 3.5px, transparent 4.6px),
    radial-gradient(circle 4.7px at 260.1px 44.6px, rgba(252, 254, 255, 0.383) 1.4px, rgba(252, 254, 255, 0.172) 2.3px, rgba(252, 254, 255, 0.046) 3.5px, transparent 4.7px),
    radial-gradient(circle 7.5px at 187.4px 184.2px, rgba(108, 130, 158, 0.559) 1.9px, rgba(108, 130, 158, 0.251) 3.2px, rgba(108, 130, 158, 0.067) 5.3px, transparent 7.5px),
    radial-gradient(circle 9px at 246.4px 64.6px, rgba(108, 130, 158, 0.396) 2.3px, rgba(108, 130, 158, 0.178) 3.8px, rgba(108, 130, 158, 0.047) 6.4px, transparent 9px),
    radial-gradient(circle 3.8px at 160.7px 188.6px, rgba(252, 254, 255, 0.5) 1.1px, rgba(252, 254, 255, 0.225) 1.9px, rgba(252, 254, 255, 0.06) 2.8px, transparent 3.8px),
    radial-gradient(circle 1.9px at 48.9px 138.2px, rgba(252, 254, 255, 0.134) 0.6px, rgba(252, 254, 255, 0.06) 0.9px, rgba(252, 254, 255, 0.016) 1.4px, transparent 1.9px),
    radial-gradient(circle 2px at 255.1px 171.5px, rgba(252, 254, 255, 0.299) 0.6px, rgba(252, 254, 255, 0.135) 1px, rgba(252, 254, 255, 0.036) 1.5px, transparent 2px),
    radial-gradient(circle 4.8px at 162.9px 28.7px, rgba(252, 254, 255, 0.138) 1.5px, rgba(252, 254, 255, 0.062) 2.4px, rgba(252, 254, 255, 0.017) 3.6px, transparent 4.8px),
    radial-gradient(circle 4.6px at 243.8px 66.6px, rgba(108, 130, 158, 0.95) 0.6px, rgba(108, 130, 158, 0.684) 1.8px, rgba(108, 130, 158, 0.399) 2.8px, rgba(108, 130, 158, 0.171) 3.6px, rgba(108, 130, 158, 0.057) 4.2px, transparent 4.6px),
    radial-gradient(circle 3px at 245.1px 68.2px, transparent 2.3px, rgba(252, 254, 255, 0.409) 2.6px, rgba(252, 254, 255, 0.143) 2.9px, transparent 3px),
    radial-gradient(circle 5.4px at 326.7px 248.2px, rgba(108, 130, 158, 0.595) 0.7px, rgba(108, 130, 158, 0.428) 2.1px, rgba(108, 130, 158, 0.25) 3.3px, rgba(108, 130, 158, 0.107) 4.3px, rgba(108, 130, 158, 0.036) 4.9px, transparent 5.4px),
    radial-gradient(circle 3.6px at 328.2px 250px, transparent 2.7px, rgba(252, 254, 255, 0.229) 3.1px, rgba(252, 254, 255, 0.08) 3.4px, transparent 3.6px),
    radial-gradient(circle 5.7px at 158.2px 254.2px, rgba(108, 130, 158, 0.755) 0.7px, rgba(108, 130, 158, 0.544) 2.2px, rgba(108, 130, 158, 0.317) 3.5px, rgba(108, 130, 158, 0.136) 4.5px, rgba(108, 130, 158, 0.045) 5.2px, transparent 5.7px),
    radial-gradient(circle 3.8px at 159.8px 256.1px, transparent 2.9px, rgba(252, 254, 255, 0.29) 3.3px, rgba(252, 254, 255, 0.102) 3.6px, transparent 3.8px),
    radial-gradient(circle 5.8px at 172.8px 74.7px, rgba(108, 130, 158, 0.873) 0.7px, rgba(108, 130, 158, 0.629) 2.2px, rgba(108, 130, 158, 0.367) 3.5px, rgba(108, 130, 158, 0.157) 4.6px, rgba(108, 130, 158, 0.052) 5.3px, transparent 5.8px),
    radial-gradient(circle 3.8px at 174.4px 76.6px, transparent 2.9px, rgba(252, 254, 255, 0.336) 3.3px, rgba(252, 254, 255, 0.118) 3.6px, transparent 3.8px),
    radial-gradient(circle 5.8px at 201px 258.3px, rgba(108, 130, 158, 0.683) 0.7px, rgba(108, 130, 158, 0.492) 2.3px, rgba(108, 130, 158, 0.287) 3.5px, rgba(108, 130, 158, 0.123) 4.6px, rgba(108, 130, 158, 0.041) 5.3px, transparent 5.8px),
    radial-gradient(circle 3.9px at 202.6px 260.3px, transparent 3px, rgba(252, 254, 255, 0.263) 3.3px, rgba(252, 254, 255, 0.092) 3.7px, transparent 3.9px),
    radial-gradient(circle 6.3px at 139.4px 223.7px, rgba(108, 130, 158, 0.504) 0.8px, rgba(108, 130, 158, 0.363) 2.4px, rgba(108, 130, 158, 0.212) 3.8px, rgba(108, 130, 158, 0.091) 5px, rgba(108, 130, 158, 0.03) 5.7px, transparent 6.3px),
    radial-gradient(circle 4.2px at 141.2px 225.8px, transparent 3.2px, rgba(252, 254, 255, 0.194) 3.6px, rgba(252, 254, 255, 0.068) 4px, transparent 4.2px),
    radial-gradient(circle 6.6px at 205.6px 45.5px, rgba(108, 130, 158, 0.559) 0.8px, rgba(108, 130, 158, 0.402) 2.6px, rgba(108, 130, 158, 0.235) 4px, rgba(108, 130, 158, 0.101) 5.2px, rgba(108, 130, 158, 0.034) 6px, transparent 6.6px),
    radial-gradient(circle 4.4px at 207.4px 47.7px, transparent 3.4px, rgba(252, 254, 255, 0.215) 3.8px, rgba(252, 254, 255, 0.075) 4.2px, transparent 4.4px),
    radial-gradient(circle 6.9px at 284.2px 261.5px, rgba(108, 130, 158, 0.716) 0.9px, rgba(108, 130, 158, 0.516) 2.7px, rgba(108, 130, 158, 0.301) 4.2px, rgba(108, 130, 158, 0.129) 5.4px, rgba(108, 130, 158, 0.043) 6.3px, transparent 6.9px),
    radial-gradient(circle 4.6px at 286.1px 263.8px, transparent 3.5px, rgba(252, 254, 255, 0.275) 3.9px, rgba(252, 254, 255, 0.096) 4.3px, transparent 4.6px),
    radial-gradient(circle 7.1px at 344.8px 149.4px, rgba(108, 130, 158, 0.464) 0.9px, rgba(108, 130, 158, 0.334) 2.8px, rgba(108, 130, 158, 0.195) 4.3px, rgba(108, 130, 158, 0.083) 5.6px, rgba(108, 130, 158, 0.028) 6.5px, transparent 7.1px),
    radial-gradient(circle 4.7px at 346.8px 151.8px, transparent 3.6px, rgba(252, 254, 255, 0.178) 4.1px, rgba(252, 254, 255, 0.062) 4.5px, transparent 4.7px),
    radial-gradient(circle 7.8px at 218.7px 30.2px, rgba(108, 130, 158, 0.56) 1px, rgba(108, 130, 158, 0.403) 3px, rgba(108, 130, 158, 0.235) 4.7px, rgba(108, 130, 158, 0.101) 6.2px, rgba(108, 130, 158, 0.034) 7.1px, transparent 7.8px),
    radial-gradient(circle 5.2px at 220.9px 32.9px, transparent 4px, rgba(252, 254, 255, 0.215) 4.5px, rgba(252, 254, 255, 0.075) 4.9px, transparent 5.2px),
    radial-gradient(circle 8px at 100.4px 277.3px, rgba(108, 130, 158, 0.95) 1px, rgba(108, 130, 158, 0.684) 3.1px, rgba(108, 130, 158, 0.399) 4.9px, rgba(108, 130, 158, 0.171) 6.3px, rgba(108, 130, 158, 0.057) 7.3px, transparent 8px),
    radial-gradient(circle 5.3px at 102.6px 280px, transparent 4.1px, rgba(252, 254, 255, 0.448) 4.6px, rgba(252, 254, 255, 0.157) 5px, transparent 5.3px),
    radial-gradient(circle 8.4px at 323.8px 263.7px, rgba(108, 130, 158, 0.95) 1.1px, rgba(108, 130, 158, 0.684) 3.3px, rgba(108, 130, 158, 0.399) 5.1px, rgba(108, 130, 158, 0.171) 6.6px, rgba(108, 130, 158, 0.057) 7.7px, transparent 8.4px),
    radial-gradient(circle 5.6px at 326.1px 266.5px, transparent 4.3px, rgba(252, 254, 255, 0.365) 4.8px, rgba(252, 254, 255, 0.128) 5.3px, transparent 5.6px),
    radial-gradient(circle 8.7px at 114.3px 301.5px, rgba(108, 130, 158, 0.95) 1.1px, rgba(108, 130, 158, 0.684) 3.4px, rgba(108, 130, 158, 0.399) 5.3px, rgba(108, 130, 158, 0.171) 6.8px, rgba(108, 130, 158, 0.057) 7.9px, transparent 8.7px),
    radial-gradient(circle 5.7px at 116.7px 304.4px, transparent 4.4px, rgba(252, 254, 255, 0.413) 5px, rgba(252, 254, 255, 0.144) 5.5px, transparent 5.7px),
    radial-gradient(circle 9.2px at 214.1px 93.1px, rgba(108, 130, 158, 0.757) 1.2px, rgba(108, 130, 158, 0.545) 3.6px, rgba(108, 130, 158, 0.318) 5.6px, rgba(108, 130, 158, 0.136) 7.3px, rgba(108, 130, 158, 0.045) 8.4px, transparent 9.2px),
    radial-gradient(circle 6.1px at 216.7px 96.2px, transparent 4.7px, rgba(252, 254, 255, 0.291) 5.3px, rgba(252, 254, 255, 0.102) 5.8px, transparent 6.1px),
    radial-gradient(circle 9.5px at 216.7px 130.8px, rgba(108, 130, 158, 0.434) 1.2px, rgba(108, 130, 158, 0.313) 3.7px, rgba(108, 130, 158, 0.182) 5.8px, rgba(108, 130, 158, 0.078) 7.5px, rgba(108, 130, 158, 0.026) 8.7px, transparent 9.5px),
    radial-gradient(circle 6.3px at 219.3px 134px, transparent 4.8px, rgba(252, 254, 255, 0.167) 5.5px, rgba(252, 254, 255, 0.058) 6px, transparent 6.3px),
    radial-gradient(circle 9.7px at 251.7px 290.6px, rgba(108, 130, 158, 0.596) 1.2px, rgba(108, 130, 158, 0.429) 3.8px, rgba(108, 130, 158, 0.25) 5.9px, rgba(108, 130, 158, 0.107) 7.6px, rgba(108, 130, 158, 0.036) 8.8px, transparent 9.7px),
    radial-gradient(circle 6.4px at 254.4px 293.9px, transparent 4.9px, rgba(252, 254, 255, 0.229) 5.5px, rgba(252, 254, 255, 0.08) 6.1px, transparent 6.4px),
    radial-gradient(circle 9.8px at 70.1px 286.9px, rgba(108, 130, 158, 0.835) 1.3px, rgba(108, 130, 158, 0.601) 3.8px, rgba(108, 130, 158, 0.351) 6px, rgba(108, 130, 158, 0.15) 7.8px, rgba(108, 130, 158, 0.05) 9px, transparent 9.8px),
    radial-gradient(circle 6.5px at 72.9px 290.2px, transparent 5px, rgba(252, 254, 255, 0.321) 5.6px, rgba(252, 254, 255, 0.112) 6.2px, transparent 6.5px),
    radial-gradient(circle 11.3px at 236.9px 45.9px, rgba(108, 130, 158, 0.8) 1.4px, rgba(108, 130, 158, 0.576) 4.4px, rgba(108, 130, 158, 0.336) 6.9px, rgba(108, 130, 158, 0.144) 8.9px, rgba(108, 130, 158, 0.048) 10.3px, transparent 11.3px),
    radial-gradient(circle 7.5px at 240px 49.7px, transparent 5.8px, rgba(252, 254, 255, 0.463) 6.5px, rgba(252, 254, 255, 0.162) 7.1px, transparent 7.5px),
    radial-gradient(circle 13.6px at 74.6px 274.8px, rgba(108, 130, 158, 0.95) 1.7px, rgba(108, 130, 158, 0.684) 5.3px, rgba(108, 130, 158, 0.399) 8.2px, rgba(108, 130, 158, 0.171) 10.7px, rgba(108, 130, 158, 0.057) 12.4px, transparent 13.6px),
    radial-gradient(circle 9px at 78.4px 279.4px, transparent 6.9px, rgba(252, 254, 255, 0.424) 7.8px, rgba(252, 254, 255, 0.148) 8.6px, transparent 9px),
    radial-gradient(circle 14.3px at 225.7px 235.8px, rgba(108, 130, 158, 0.95) 1.8px, rgba(108, 130, 158, 0.684) 5.6px, rgba(108, 130, 158, 0.399) 8.7px, rgba(108, 130, 158, 0.171) 11.3px, rgba(108, 130, 158, 0.057) 13.1px, transparent 14.3px),
    radial-gradient(circle 9.5px at 229.7px 240.7px, transparent 7.3px, rgba(252, 254, 255, 0.435) 8.2px, rgba(252, 254, 255, 0.152) 9px, transparent 9.5px),
    radial-gradient(circle 14.3px at 31.5px 178px, rgba(108, 130, 158, 0.95) 1.8px, rgba(108, 130, 158, 0.684) 5.6px, rgba(108, 130, 158, 0.399) 8.7px, rgba(108, 130, 158, 0.171) 11.3px, rgba(108, 130, 158, 0.057) 13.1px, transparent 14.3px),
    radial-gradient(circle 9.5px at 35.5px 182.9px, transparent 7.3px, rgba(252, 254, 255, 0.398) 8.2px, rgba(252, 254, 255, 0.139) 9px, transparent 9.5px),
    radial-gradient(circle 16px at 215.4px 115.6px, rgba(108, 130, 158, 0.699) 2px, rgba(108, 130, 158, 0.503) 6.2px, rgba(108, 130, 158, 0.293) 9.7px, rgba(108, 130, 158, 0.126) 12.7px, rgba(108, 130, 158, 0.042) 14.6px, transparent 16px),
    radial-gradient(circle 10.6px at 219.9px 121px, transparent 8.2px, rgba(252, 254, 255, 0.269) 9.2px, rgba(252, 254, 255, 0.094) 10.1px, transparent 10.6px),
    radial-gradient(circle 17px at 108.7px 148px, rgba(108, 130, 158, 0.597) 2.2px, rgba(108, 130, 158, 0.43) 6.6px, rgba(108, 130, 158, 0.251) 10.3px, rgba(108, 130, 158, 0.107) 13.4px, rgba(108, 130, 158, 0.036) 15.5px, transparent 17px),
    radial-gradient(circle 11.2px at 113.5px 153.7px, transparent 8.6px, rgba(252, 254, 255, 0.346) 9.7px, rgba(252, 254, 255, 0.121) 10.7px, transparent 11.2px),
    radial-gradient(circle 18.1px at 67.5px 221.8px, rgba(108, 130, 158, 0.909) 2.3px, rgba(108, 130, 158, 0.655) 7.1px, rgba(108, 130, 158, 0.382) 11px, rgba(108, 130, 158, 0.164) 14.3px, rgba(108, 130, 158, 0.055) 16.5px, transparent 18.1px),
    radial-gradient(circle 12px at 72.6px 227.9px, transparent 9.2px, rgba(252, 254, 255, 0.35) 10.4px, rgba(252, 254, 255, 0.122) 11.4px, transparent 12px),
    radial-gradient(circle 21.4px at 142.8px 255.3px, rgba(108, 130, 158, 0.605) 2.7px, rgba(108, 130, 158, 0.436) 8.3px, rgba(108, 130, 158, 0.254) 13px, rgba(108, 130, 158, 0.109) 16.9px, rgba(108, 130, 158, 0.036) 19.5px, transparent 21.4px),
    radial-gradient(circle 14.1px at 148.8px 262.6px, transparent 10.9px, rgba(252, 254, 255, 0.233) 12.2px, rgba(252, 254, 255, 0.081) 13.5px, transparent 14.1px),
    radial-gradient(circle 23.4px at 287.7px 95px, rgba(108, 130, 158, 0.95) 3px, rgba(108, 130, 158, 0.684) 9.1px, rgba(108, 130, 158, 0.399) 14.2px, rgba(108, 130, 158, 0.171) 18.5px, rgba(108, 130, 158, 0.057) 21.4px, transparent 23.4px),
    radial-gradient(circle 15.5px at 294.3px 103px, transparent 11.9px, rgba(252, 254, 255, 0.428) 13.4px, rgba(252, 254, 255, 0.15) 14.8px, transparent 15.5px),
    radial-gradient(circle 43.9px at 252px 96.6px, rgba(108, 130, 158, 0.708) 5.6px, rgba(108, 130, 158, 0.51) 17.1px, rgba(108, 130, 158, 0.298) 26.7px, rgba(108, 130, 158, 0.128) 34.7px, rgba(108, 130, 158, 0.043) 40.1px, transparent 43.9px),
    radial-gradient(circle 29.1px at 264.3px 111.5px, transparent 22.4px, rgba(252, 254, 255, 0.272) 25.2px, rgba(252, 254, 255, 0.095) 27.7px, transparent 29.1px),
    radial-gradient(circle 43.9px at 184.1px 192.6px, rgba(108, 130, 158, 0.904) 5.6px, rgba(108, 130, 158, 0.651) 17.1px, rgba(108, 130, 158, 0.38) 26.7px, rgba(108, 130, 158, 0.163) 34.7px, rgba(108, 130, 158, 0.054) 40.1px, transparent 43.9px),
    radial-gradient(circle 29.1px at 196.4px 207.4px, transparent 22.4px, rgba(252, 254, 255, 0.348) 25.2px, rgba(252, 254, 255, 0.122) 27.7px, transparent 29.1px),
    radial-gradient(circle 45.2px at 164.8px 153.4px, rgba(108, 130, 158, 0.95) 5.8px, rgba(108, 130, 158, 0.684) 17.6px, rgba(108, 130, 158, 0.399) 27.4px, rgba(108, 130, 158, 0.171) 35.7px, rgba(108, 130, 158, 0.057) 41.2px, transparent 45.2px),
    radial-gradient(circle 29.9px at 177.4px 168.6px, transparent 23px, rgba(252, 254, 255, 0.432) 25.9px, rgba(252, 254, 255, 0.151) 28.5px, transparent 29.9px),
    radial-gradient(circle 45.8px at 232.5px 185.1px, rgba(108, 130, 158, 0.464) 5.8px, rgba(108, 130, 158, 0.334) 17.8px, rgba(108, 130, 158, 0.195) 27.8px, rgba(108, 130, 158, 0.084) 36.2px, rgba(108, 130, 158, 0.028) 41.8px, transparent 45.8px),
    radial-gradient(circle 30.3px at 245.3px 200.6px, transparent 23.3px, rgba(252, 254, 255, 0.179) 26.3px, rgba(252, 254, 255, 0.062) 28.9px, transparent 30.3px),
    radial-gradient(circle 75.6px at 109.8px 149.4px, rgba(252, 254, 255, 0.381) 15.1px, rgba(252, 254, 255, 0.154) 30.2px, rgba(252, 254, 255, 0.054) 47.5px, transparent 75.6px),
    radial-gradient(circle 50.4px at 237.6px 46.8px, rgba(252, 254, 255, 0.422) 10.1px, rgba(252, 254, 255, 0.171) 20.2px, rgba(252, 254, 255, 0.06) 31.7px, transparent 50.4px),
    radial-gradient(circle 46.7px at 96.1px 82.8px, rgba(126, 146, 172, 0.766) 17.7px, rgba(126, 146, 172, 0.613) 26.4px, rgba(126, 146, 172, 0.398) 33.6px, rgba(126, 146, 172, 0.184) 39.7px, rgba(126, 146, 172, 0.061) 43.8px, transparent 46.7px),
    radial-gradient(circle 46.7px at 130.7px 82.8px, rgba(126, 146, 172, 0.766) 17.7px, rgba(126, 146, 172, 0.613) 26.4px, rgba(126, 146, 172, 0.398) 33.6px, rgba(126, 146, 172, 0.184) 39.7px, rgba(126, 146, 172, 0.061) 43.8px, transparent 46.7px),
    radial-gradient(circle 32px at 135.3px 95.8px, rgba(126, 146, 172, 0.755) 12.1px, rgba(126, 146, 172, 0.604) 18.1px, rgba(126, 146, 172, 0.393) 23px, rgba(126, 146, 172, 0.181) 27.2px, rgba(126, 146, 172, 0.06) 30px, transparent 32px),
    radial-gradient(circle 32px at 157.8px 95.8px, rgba(126, 146, 172, 0.755) 12.1px, rgba(126, 146, 172, 0.604) 18.1px, rgba(126, 146, 172, 0.393) 23px, rgba(126, 146, 172, 0.181) 27.2px, rgba(126, 146, 172, 0.06) 30px, transparent 32px),
    radial-gradient(circle 29.4px at 72.1px 93.6px, rgba(126, 146, 172, 0.752) 11.2px, rgba(126, 146, 172, 0.601) 16.6px, rgba(126, 146, 172, 0.391) 21.2px, rgba(126, 146, 172, 0.18) 25px, rgba(126, 146, 172, 0.06) 27.6px, transparent 29.4px),
    radial-gradient(circle 29.4px at 92.8px 93.6px, rgba(126, 146, 172, 0.752) 11.2px, rgba(126, 146, 172, 0.601) 16.6px, rgba(126, 146, 172, 0.391) 21.2px, rgba(126, 146, 172, 0.18) 25px, rgba(126, 146, 172, 0.06) 27.6px, transparent 29.4px),
    radial-gradient(circle 24.2px at 108.1px 58.3px, rgba(126, 146, 172, 0.761) 9.2px, rgba(126, 146, 172, 0.609) 13.7px, rgba(126, 146, 172, 0.396) 17.4px, rgba(126, 146, 172, 0.183) 20.6px, rgba(126, 146, 172, 0.061) 22.7px, transparent 24.2px),
    radial-gradient(circle 24.2px at 137.4px 58.3px, rgba(126, 146, 172, 0.761) 9.2px, rgba(126, 146, 172, 0.609) 13.7px, rgba(126, 146, 172, 0.396) 17.4px, rgba(126, 146, 172, 0.183) 20.6px, rgba(126, 146, 172, 0.061) 22.7px, transparent 24.2px),
    radial-gradient(circle 21.6px at 85.8px 62.6px, rgba(126, 146, 172, 0.733) 8.2px, rgba(126, 146, 172, 0.586) 12.2px, rgba(126, 146, 172, 0.381) 15.6px, rgba(126, 146, 172, 0.176) 18.4px, rgba(126, 146, 172, 0.059) 20.3px, transparent 21.6px),
    radial-gradient(circle 21.6px at 106.5px 62.6px, rgba(126, 146, 172, 0.733) 8.2px, rgba(126, 146, 172, 0.586) 12.2px, rgba(126, 146, 172, 0.381) 15.6px, rgba(126, 146, 172, 0.176) 18.4px, rgba(126, 146, 172, 0.059) 20.3px, transparent 21.6px),
    radial-gradient(circle 19px at 126.2px 112.3px, rgba(126, 146, 172, 0.754) 7.2px, rgba(126, 146, 172, 0.603) 10.8px, rgba(126, 146, 172, 0.392) 13.7px, rgba(126, 146, 172, 0.181) 16.2px, rgba(126, 146, 172, 0.06) 17.8px, transparent 19px),
    radial-gradient(circle 19px at 145.2px 112.3px, rgba(126, 146, 172, 0.754) 7.2px, rgba(126, 146, 172, 0.603) 10.8px, rgba(126, 146, 172, 0.392) 13.7px, rgba(126, 146, 172, 0.181) 16.2px, rgba(126, 146, 172, 0.06) 17.8px, transparent 19px),
    radial-gradient(circle 19.9px at 152.6px 79.2px, rgba(126, 146, 172, 0.748) 7.6px, rgba(126, 146, 172, 0.599) 11.2px, rgba(126, 146, 172, 0.389) 14.3px, rgba(126, 146, 172, 0.18) 16.9px, rgba(126, 146, 172, 0.06) 18.6px, transparent 19.9px),
    radial-gradient(circle 19.9px at 166.4px 79.2px, rgba(126, 146, 172, 0.748) 7.6px, rgba(126, 146, 172, 0.599) 11.2px, rgba(126, 146, 172, 0.389) 14.3px, rgba(126, 146, 172, 0.18) 16.9px, rgba(126, 146, 172, 0.06) 18.6px, transparent 19.9px),
    radial-gradient(circle 20.7px at 66.6px 75.6px, rgba(126, 146, 172, 0.773) 7.9px, rgba(126, 146, 172, 0.618) 11.7px, rgba(126, 146, 172, 0.402) 15px, rgba(126, 146, 172, 0.185) 17.7px, rgba(126, 146, 172, 0.062) 19.5px, transparent 20.7px),
    radial-gradient(circle 20.7px at 75.2px 75.6px, rgba(126, 146, 172, 0.773) 7.9px, rgba(126, 146, 172, 0.618) 11.7px, rgba(126, 146, 172, 0.402) 15px, rgba(126, 146, 172, 0.185) 17.7px, rgba(126, 146, 172, 0.062) 19.5px, transparent 20.7px),
    radial-gradient(circle 18.1px at 90.5px 113.8px, rgba(126, 146, 172, 0.771) 6.9px, rgba(126, 146, 172, 0.617) 10.3px, rgba(126, 146, 172, 0.401) 13.1px, rgba(126, 146, 172, 0.185) 15.4px, rgba(126, 146, 172, 0.062) 17px, transparent 18.1px),
    radial-gradient(circle 18.1px at 114.7px 113.8px, rgba(126, 146, 172, 0.771) 6.9px, rgba(126, 146, 172, 0.617) 10.3px, rgba(126, 146, 172, 0.401) 13.1px, rgba(126, 146, 172, 0.185) 15.4px, rgba(126, 146, 172, 0.062) 17px, transparent 18.1px),
    radial-gradient(circle 15.6px at 143.9px 108px, rgba(126, 146, 172, 0.742) 5.9px, rgba(126, 146, 172, 0.593) 8.8px, rgba(126, 146, 172, 0.386) 11.2px, rgba(126, 146, 172, 0.178) 13.2px, rgba(126, 146, 172, 0.059) 14.6px, transparent 15.6px),
    radial-gradient(circle 15.6px at 157.8px 108px, rgba(126, 146, 172, 0.742) 5.9px, rgba(126, 146, 172, 0.593) 8.8px, rgba(126, 146, 172, 0.386) 11.2px, rgba(126, 146, 172, 0.178) 13.2px, rgba(126, 146, 172, 0.059) 14.6px, transparent 15.6px),
    radial-gradient(circle 33.7px at 202.8px 73.8px, rgba(126, 146, 172, 0.759) 12.8px, rgba(126, 146, 172, 0.607) 19.1px, rgba(126, 146, 172, 0.395) 24.3px, rgba(126, 146, 172, 0.182) 28.7px, rgba(126, 146, 172, 0.061) 31.6px, transparent 33.7px),
    radial-gradient(circle 33.7px at 218.4px 73.8px, rgba(126, 146, 172, 0.759) 12.8px, rgba(126, 146, 172, 0.607) 19.1px, rgba(126, 146, 172, 0.395) 24.3px, rgba(126, 146, 172, 0.182) 28.7px, rgba(126, 146, 172, 0.061) 31.6px, transparent 33.7px),
    radial-gradient(circle 23.3px at 225.4px 86px, rgba(126, 146, 172, 0.773) 8.9px, rgba(126, 146, 172, 0.618) 13.2px, rgba(126, 146, 172, 0.402) 16.8px, rgba(126, 146, 172, 0.186) 19.9px, rgba(126, 146, 172, 0.062) 21.9px, transparent 23.3px),
    radial-gradient(circle 23.3px at 237.5px 86px, rgba(126, 146, 172, 0.773) 8.9px, rgba(126, 146, 172, 0.618) 13.2px, rgba(126, 146, 172, 0.402) 16.8px, rgba(126, 146, 172, 0.186) 19.9px, rgba(126, 146, 172, 0.062) 21.9px, transparent 23.3px),
    radial-gradient(circle 19.9px at 185.8px 83.9px, rgba(126, 146, 172, 0.791) 7.6px, rgba(126, 146, 172, 0.633) 11.2px, rgba(126, 146, 172, 0.411) 14.3px, rgba(126, 146, 172, 0.19) 16.9px, rgba(126, 146, 172, 0.063) 18.6px, transparent 19.9px),
    radial-gradient(circle 19.9px at 197.9px 83.9px, rgba(126, 146, 172, 0.791) 7.6px, rgba(126, 146, 172, 0.633) 11.2px, rgba(126, 146, 172, 0.411) 14.3px, rgba(126, 146, 172, 0.19) 16.9px, rgba(126, 146, 172, 0.063) 18.6px, transparent 19.9px),
    radial-gradient(circle 16.4px at 208px 56.5px, rgba(126, 146, 172, 0.795) 6.2px, rgba(126, 146, 172, 0.636) 9.3px, rgba(126, 146, 172, 0.413) 11.8px, rgba(126, 146, 172, 0.191) 14px, rgba(126, 146, 172, 0.064) 15.4px, transparent 16.4px),
    radial-gradient(circle 16.4px at 221.8px 56.5px, rgba(126, 146, 172, 0.795) 6.2px, rgba(126, 146, 172, 0.636) 9.3px, rgba(126, 146, 172, 0.413) 11.8px, rgba(126, 146, 172, 0.191) 14px, rgba(126, 146, 172, 0.064) 15.4px, transparent 16.4px),
    radial-gradient(circle 16.4px at 184px 64.4px, rgba(126, 146, 172, 0.775) 6.2px, rgba(126, 146, 172, 0.62) 9.3px, rgba(126, 146, 172, 0.403) 11.8px, rgba(126, 146, 172, 0.186) 14px, rgba(126, 146, 172, 0.062) 15.4px, transparent 16.4px),
    radial-gradient(circle 16.4px at 192.6px 64.4px, rgba(126, 146, 172, 0.775) 6.2px, rgba(126, 146, 172, 0.62) 9.3px, rgba(126, 146, 172, 0.403) 11.8px, rgba(126, 146, 172, 0.186) 14px, rgba(126, 146, 172, 0.062) 15.4px, transparent 16.4px),
    radial-gradient(circle 15.6px at 232.3px 66.6px, rgba(126, 146, 172, 0.768) 5.9px, rgba(126, 146, 172, 0.614) 8.8px, rgba(126, 146, 172, 0.399) 11.2px, rgba(126, 146, 172, 0.184) 13.2px, rgba(126, 146, 172, 0.061) 14.6px, transparent 15.6px),
    radial-gradient(circle 15.6px at 239.3px 66.6px, rgba(126, 146, 172, 0.768) 5.9px, rgba(126, 146, 172, 0.614) 8.8px, rgba(126, 146, 172, 0.399) 11.2px, rgba(126, 146, 172, 0.184) 13.2px, rgba(126, 146, 172, 0.061) 14.6px, transparent 15.6px),
    radial-gradient(circle 34.6px at 232.4px 118.8px, rgba(126, 146, 172, 0.688) 13.1px, rgba(126, 146, 172, 0.55) 19.6px, rgba(126, 146, 172, 0.358) 24.9px, rgba(126, 146, 172, 0.165) 29.4px, rgba(126, 146, 172, 0.055) 32.4px, transparent 34.6px),
    radial-gradient(circle 34.6px at 251.4px 118.8px, rgba(126, 146, 172, 0.688) 13.1px, rgba(126, 146, 172, 0.55) 19.6px, rgba(126, 146, 172, 0.358) 24.9px, rgba(126, 146, 172, 0.165) 29.4px, rgba(126, 146, 172, 0.055) 32.4px, transparent 34.6px),
    radial-gradient(circle 23.3px at 257.2px 135.4px, rgba(126, 146, 172, 0.701) 8.9px, rgba(126, 146, 172, 0.56) 13.2px, rgba(126, 146, 172, 0.364) 16.8px, rgba(126, 146, 172, 0.168) 19.9px, rgba(126, 146, 172, 0.056) 21.9px, transparent 23.3px),
    radial-gradient(circle 23.3px at 272.7px 135.4px, rgba(126, 146, 172, 0.701) 8.9px, rgba(126, 146, 172, 0.56) 13.2px, rgba(126, 146, 172, 0.364) 16.8px, rgba(126, 146, 172, 0.168) 19.9px, rgba(126, 146, 172, 0.056) 21.9px, transparent 23.3px),
    radial-gradient(circle 20.7px at 217px 103.7px, rgba(126, 146, 172, 0.668) 7.9px, rgba(126, 146, 172, 0.534) 11.7px, rgba(126, 146, 172, 0.347) 15px, rgba(126, 146, 172, 0.16) 17.7px, rgba(126, 146, 172, 0.053) 19.5px, transparent 20.7px),
    radial-gradient(circle 20.7px at 230.8px 103.7px, rgba(126, 146, 172, 0.668) 7.9px, rgba(126, 146, 172, 0.534) 11.7px, rgba(126, 146, 172, 0.347) 15px, rgba(126, 146, 172, 0.16) 17.7px, rgba(126, 146, 172, 0.053) 19.5px, transparent 20.7px),
    radial-gradient(circle 21.6px at 244.9px 113px, rgba(126, 146, 172, 0.695) 8.2px, rgba(126, 146, 172, 0.556) 12.2px, rgba(126, 146, 172, 0.361) 15.6px, rgba(126, 146, 172, 0.167) 18.4px, rgba(126, 146, 172, 0.056) 20.3px, transparent 21.6px),
    radial-gradient(circle 21.6px at 260.5px 113px, rgba(126, 146, 172, 0.695) 8.2px, rgba(126, 146, 172, 0.556) 12.2px, rgba(126, 146, 172, 0.361) 15.6px, rgba(126, 146, 172, 0.167) 18.4px, rgba(126, 146, 172, 0.056) 20.3px, transparent 21.6px),
    radial-gradient(circle 17.3px at 269.4px 111.6px, rgba(126, 146, 172, 0.664) 6.6px, rgba(126, 146, 172, 0.531) 9.8px, rgba(126, 146, 172, 0.345) 12.5px, rgba(126, 146, 172, 0.159) 14.7px, rgba(126, 146, 172, 0.053) 16.2px, transparent 17.3px),
    radial-gradient(circle 17.3px at 276.3px 111.6px, rgba(126, 146, 172, 0.664) 6.6px, rgba(126, 146, 172, 0.531) 9.8px, rgba(126, 146, 172, 0.345) 12.5px, rgba(126, 146, 172, 0.159) 14.7px, rgba(126, 146, 172, 0.053) 16.2px, transparent 17.3px),
    radial-gradient(circle 17.3px at 227.8px 143.3px, rgba(126, 146, 172, 0.671) 6.6px, rgba(126, 146, 172, 0.537) 9.8px, rgba(126, 146, 172, 0.349) 12.5px, rgba(126, 146, 172, 0.161) 14.7px, rgba(126, 146, 172, 0.054) 16.2px, transparent 17.3px),
    radial-gradient(circle 17.3px at 241.6px 143.3px, rgba(126, 146, 172, 0.671) 6.6px, rgba(126, 146, 172, 0.537) 9.8px, rgba(126, 146, 172, 0.349) 12.5px, rgba(126, 146, 172, 0.161) 14.7px, rgba(126, 146, 172, 0.054) 16.2px, transparent 17.3px),
    radial-gradient(circle 19px at 282.8px 85.7px, rgba(126, 146, 172, 0.703) 7.2px, rgba(126, 146, 172, 0.562) 10.8px, rgba(126, 146, 172, 0.365) 13.7px, rgba(126, 146, 172, 0.169) 16.2px, rgba(126, 146, 172, 0.056) 17.8px, transparent 19px),
    radial-gradient(circle 19px at 293.2px 85.7px, rgba(126, 146, 172, 0.703) 7.2px, rgba(126, 146, 172, 0.562) 10.8px, rgba(126, 146, 172, 0.365) 13.7px, rgba(126, 146, 172, 0.169) 16.2px, rgba(126, 146, 172, 0.056) 17.8px, transparent 19px),
    radial-gradient(circle 44.1px at 71.3px 145.3px, rgba(126, 146, 172, 0.72) 16.7px, rgba(126, 146, 172, 0.576) 24.9px, rgba(126, 146, 172, 0.374) 31.8px, rgba(126, 146, 172, 0.173) 37.5px, rgba(126, 146, 172, 0.058) 41.3px, transparent 44.1px),
    radial-gradient(circle 44.1px at 71.3px 164.3px, rgba(126, 146, 172, 0.72) 16.7px, rgba(126, 146, 172, 0.576) 24.9px, rgba(126, 146, 172, 0.374) 31.8px, rgba(126, 146, 172, 0.173) 37.5px, rgba(126, 146, 172, 0.058) 41.3px, transparent 44.1px),
    radial-gradient(circle 36.3px at 82.8px 188.2px, rgba(126, 146, 172, 0.732) 13.8px, rgba(126, 146, 172, 0.585) 20.5px, rgba(126, 146, 172, 0.38) 26.2px, rgba(126, 146, 172, 0.176) 30.9px, rgba(126, 146, 172, 0.059) 34px, transparent 36.3px),
    radial-gradient(circle 36.3px at 82.8px 193.4px, rgba(126, 146, 172, 0.732) 13.8px, rgba(126, 146, 172, 0.585) 20.5px, rgba(126, 146, 172, 0.38) 26.2px, rgba(126, 146, 172, 0.176) 30.9px, rgba(126, 146, 172, 0.059) 34px, transparent 36.3px),
    radial-gradient(circle 32.8px at 61.9px 119.5px, rgba(126, 146, 172, 0.709) 12.5px, rgba(126, 146, 172, 0.567) 18.6px, rgba(126, 146, 172, 0.369) 23.7px, rgba(126, 146, 172, 0.17) 27.9px, rgba(126, 146, 172, 0.057) 30.8px, transparent 32.8px),
    radial-gradient(circle 29.4px at 90.7px 139.7px, rgba(126, 146, 172, 0.736) 11.2px, rgba(126, 146, 172, 0.589) 16.6px, rgba(126, 146, 172, 0.383) 21.2px, rgba(126, 146, 172, 0.177) 25px, rgba(126, 146, 172, 0.059) 27.6px, transparent 29.4px),
    radial-gradient(circle 26.8px at 57.6px 172.2px, rgba(126, 146, 172, 0.71) 10.2px, rgba(126, 146, 172, 0.568) 15.2px, rgba(126, 146, 172, 0.369) 19.3px, rgba(126, 146, 172, 0.17) 22.8px, rgba(126, 146, 172, 0.057) 25.1px, transparent 26.8px),
    radial-gradient(circle 26.8px at 57.6px 179.1px, rgba(126, 146, 172, 0.71) 10.2px, rgba(126, 146, 172, 0.568) 15.2px, rgba(126, 146, 172, 0.369) 19.3px, rgba(126, 146, 172, 0.17) 22.8px, rgba(126, 146, 172, 0.057) 25.1px, transparent 26.8px),
    radial-gradient(circle 25.1px at 88.6px 171.8px, rgba(126, 146, 172, 0.727) 9.5px, rgba(126, 146, 172, 0.581) 14.2px, rgba(126, 146, 172, 0.378) 18.1px, rgba(126, 146, 172, 0.174) 21.3px, rgba(126, 146, 172, 0.058) 23.5px, transparent 25.1px),
    radial-gradient(circle 25.1px at 88.6px 175.2px, rgba(126, 146, 172, 0.727) 9.5px, rgba(126, 146, 172, 0.581) 14.2px, rgba(126, 146, 172, 0.378) 18.1px, rgba(126, 146, 172, 0.174) 21.3px, rgba(126, 146, 172, 0.058) 23.5px, transparent 25.1px),
    radial-gradient(circle 36.3px at 158px 210.6px, rgba(126, 146, 172, 0.69) 13.8px, rgba(126, 146, 172, 0.552) 20.5px, rgba(126, 146, 172, 0.359) 26.2px, rgba(126, 146, 172, 0.166) 30.9px, rgba(126, 146, 172, 0.055) 34px, transparent 36.3px),
    radial-gradient(circle 36.3px at 180.4px 210.6px, rgba(126, 146, 172, 0.69) 13.8px, rgba(126, 146, 172, 0.552) 20.5px, rgba(126, 146, 172, 0.359) 26.2px, rgba(126, 146, 172, 0.166) 30.9px, rgba(126, 146, 172, 0.055) 34px, transparent 36.3px),
    radial-gradient(circle 25.1px at 189.5px 223.6px, rgba(126, 146, 172, 0.704) 9.5px, rgba(126, 146, 172, 0.563) 14.2px, rgba(126, 146, 172, 0.366) 18.1px, rgba(126, 146, 172, 0.169) 21.3px, rgba(126, 146, 172, 0.056) 23.5px, transparent 25.1px),
    radial-gradient(circle 25.1px at 205.1px 223.6px, rgba(126, 146, 172, 0.704) 9.5px, rgba(126, 146, 172, 0.563) 14.2px, rgba(126, 146, 172, 0.366) 18.1px, rgba(126, 146, 172, 0.169) 21.3px, rgba(126, 146, 172, 0.056) 23.5px, transparent 25.1px),
    radial-gradient(circle 22.5px at 138.4px 221.4px, rgba(126, 146, 172, 0.7) 8.5px, rgba(126, 146, 172, 0.56) 12.7px, rgba(126, 146, 172, 0.364) 16.2px, rgba(126, 146, 172, 0.168) 19.1px, rgba(126, 146, 172, 0.056) 21.1px, transparent 22.5px),
    radial-gradient(circle 22.5px at 153.9px 221.4px, rgba(126, 146, 172, 0.7) 8.5px, rgba(126, 146, 172, 0.56) 12.7px, rgba(126, 146, 172, 0.364) 16.2px, rgba(126, 146, 172, 0.168) 19.1px, rgba(126, 146, 172, 0.056) 21.1px, transparent 22.5px),
    radial-gradient(circle 24.2px at 246px 196.2px, rgba(126, 146, 172, 0.74) 9.2px, rgba(126, 146, 172, 0.592) 13.7px, rgba(126, 146, 172, 0.385) 17.4px, rgba(126, 146, 172, 0.178) 20.6px, rgba(126, 146, 172, 0.059) 22.7px, transparent 24.2px),
    radial-gradient(circle 24.2px at 258px 196.2px, rgba(126, 146, 172, 0.74) 9.2px, rgba(126, 146, 172, 0.592) 13.7px, rgba(126, 146, 172, 0.385) 17.4px, rgba(126, 146, 172, 0.178) 20.6px, rgba(126, 146, 172, 0.059) 22.7px, transparent 24.2px),
    radial-gradient(circle 17.3px at 262.7px 207px, rgba(126, 146, 172, 0.745) 6.6px, rgba(126, 146, 172, 0.596) 9.8px, rgba(126, 146, 172, 0.388) 12.5px, rgba(126, 146, 172, 0.179) 14.7px, rgba(126, 146, 172, 0.06) 16.2px, transparent 17.3px),
    radial-gradient(circle 17.3px at 273px 207px, rgba(126, 146, 172, 0.745) 6.6px, rgba(126, 146, 172, 0.596) 9.8px, rgba(126, 146, 172, 0.388) 12.5px, rgba(126, 146, 172, 0.179) 14.7px, rgba(126, 146, 172, 0.06) 16.2px, transparent 17.3px);
}
#header .heading a {
  position: relative;
  z-index: 2;
}
#header .primary,
#header #user_nav,
#header .user,
#header #greeting,
#header .search,
#header #site_search {
  position: relative;
}
#header .heading a {
  color: #26303f;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif;
  font-size: 2.9em;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  text-shadow: 0 0 30px rgba(196, 210, 228, 0.95),
    0 0 60px rgba(196, 210, 228, 0.6);
}
#header .heading a:hover {
  color: #4a6180;
  text-decoration: none;
}
#header .primary {
  background: transparent;
  border-top: 3px double #4a6180;
  border-bottom: 3px double rgba(74, 97, 128, 0.4);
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
  color: rgba(74, 97, 128, 0.45);
  font-size: 0.62em;
  vertical-align: middle;
}
#header .primary a,
#header .user a,
#header #greeting a {
  color: #26303f;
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
  color: #4a6180;
  text-decoration: none;
  text-shadow: 0 0 12px rgba(74, 97, 128, 0.7);
}
#header .primary .menu,
#header ul.menu,
#header #user_nav .menu {
  background: #f4f6fa !important;
  background-image: none !important;
  border: 3px double #4a6180 !important;
  box-shadow: 0 10px 40px rgba(120, 140, 165, 0.262) !important;
  text-align: left;
}
#header .primary .menu li,
#header ul.menu li {
  background: transparent !important;
  border-bottom: 1px solid rgba(74, 97, 128, 0.14) !important;
}
#header .primary .menu a,
#header ul.menu a {
  background: transparent !important;
  background-image: none !important;
  color: #26303f !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.64em !important;
}
#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: #dbe2ec !important;
  color: #4a6180 !important;
  text-decoration: none !important;
}
#header .search input,
#header #site_search input {
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(74, 97, 128, 0.5);
  border-radius: 0;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.22em !important;
  font-size: 0.64em !important;
  color: #26303f !important;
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
  border-bottom: 1px solid #4a6180 !important;
  box-shadow: none !important;
  outline: none !important;
  color: #4a6180 !important;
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
  color: #4a6180 !important;
  text-decoration: none !important;
}
#small_login {
  background: #f4f6fa;
  border: 3px double #4a6180;
  text-align: left;
}
#outer #header h2.collections {
  background: #dbe2ec !important;
  color: #4a6180 !important;
  border-radius: 0 !important;
}
#dashboard,
#dashboard ul,
#dashboard li {
  border: none;
  background: transparent;
}
#dashboard a {
  color: #3f6ea3;
  background: transparent;
  border: none;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  font-size: 0.64em;
}
#dashboard a:hover,
#dashboard a:focus {
  color: #4a6180;
  background: transparent;
  text-decoration: underline;
}
#dashboard .heading,
#dashboard h4.heading,
#dashboard h4.landmark.heading {
  background: transparent !important;
  background-image: none !important;
  color: #4a6180 !important;
  border: none !important;
  border-bottom: 1px solid rgba(74, 97, 128, 0.3) !important;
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
  color: #4a6180 !important;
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
  color: #4a6180 !important;
  border: none !important;
  border-bottom: 1px solid #4a6180 !important;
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
  color: #4a6180 !important;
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
  border-color: rgba(74, 97, 128, 0.35) !important;
  box-shadow: none !important;
}
#outer #dashboard:before,
#outer #dashboard:after {
  background: rgba(74, 97, 128, 0.4) !important;
  border-color: rgba(74, 97, 128, 0.4) !important;
  height: 1px !important;
}
#main {
  max-width: 72em;
  margin: 0 auto;
  padding: 2em 3vw 6em;
  border-left: 1px solid rgba(74, 97, 128, 0.08);
  border-right: 1px solid rgba(74, 97, 128, 0.08);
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
  color: #4a6180;
  text-shadow: 0 0 30px rgba(196, 210, 228, 0.95);
}
#main h2.heading:after {
  content: "❦   ✦   ❦";
  display: block;
  margin: 0.5em auto 1.2em;
  color: rgba(74, 97, 128, 0.5);
  font-size: 0.34em;
  letter-spacing: 0.5em;
}
.preface .byline {
  text-align: center;
}
input,
textarea,
select {
  background: #fafbfd;
  color: #26303f;
  border: 1px solid rgba(74, 97, 128, 0.3);
  border-radius: 0;
  box-shadow: inset 0 2px 10px rgba(120, 140, 165, 0.21);
}
input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background: #fafbfd !important;
  background-image: none !important;
  color: #26303f !important;
  border-color: #4a6180 !important;
  box-shadow: inset 0 2px 10px rgba(120, 140, 165, 0.21), 0 0 16px rgba(74, 97, 128, 0.22) !important;
  outline: none !important;
}
#outer input[type="file"],
#outer #main input[type="file"] {
  background: #fafbfd !important;
  background-image: none !important;
  color: #26303f !important;
  border: 1px solid rgba(74, 97, 128, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: inset 0 2px 10px rgba(120, 140, 165, 0.21) !important;
  padding: 0.55em 0.7em !important;
  max-width: 100% !important;
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.92em !important;
  cursor: pointer !important;
}
#outer input[type="file"]::file-selector-button {
  appearance: none;
  background: #fafbfd;
  background-image: none;
  border: 3px double #4a6180;
  border-radius: 0;
  box-shadow: inset 0 0 14px rgba(196, 210, 228, 0.55);
  color: #4a6180;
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
  background: #4a6180;
  color: #eef1f5;
  border-color: #4a6180;
}
#outer input[type="file"]::-webkit-file-upload-button {
  appearance: none;
  background: #fafbfd;
  background-image: none;
  border: 3px double #4a6180;
  border-radius: 0;
  box-shadow: inset 0 0 14px rgba(196, 210, 228, 0.55);
  color: #4a6180;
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
  background: #4a6180;
  color: #eef1f5;
  border-color: #4a6180;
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
  background: #fafbfd !important;
  background-image: none !important;
  border: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 14px rgba(196, 210, 228, 0.55) !important;
  text-shadow: none !important;
  color: #4a6180 !important;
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
  background: #4a6180 !important;
  color: #eef1f5 !important;
  border-color: #4a6180 !important;
  box-shadow: 0 0 22px rgba(74, 97, 128, 0.45) !important;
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
  background: #dbe2ec !important;
  background-image: none !important;
  color: #4a6180 !important;
  border: 3px double #4a6180 !important;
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
  color: #4a6180 !important;
}
#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.3 !important;
  cursor: default !important;
  border-color: rgba(74, 97, 128, 0.25) !important;
  color: rgba(38, 48, 63, 0.4) !important;
}
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover {
  background: #fafbfd !important;
  color: rgba(38, 48, 63, 0.4) !important;
  border-color: rgba(74, 97, 128, 0.25) !important;
  box-shadow: none !important;
}
#outer #main fieldset legend {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  color: #4a6180 !important;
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
  background: #fafbfd !important;
  border: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #4a6180 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.48em !important;
  padding: 0.65em 1.4em !important;
}
#outer #main fieldset legend .action:hover,
#outer #main fieldset legend .action:focus {
  background: #4a6180 !important;
  color: #eef1f5 !important;
}
#outer #main ul.expandable.secondary,
#outer #main #chapter_index {
  background: #f4f6fa !important;
  border: 3px double #4a6180 !important;
  box-shadow: 0 10px 40px rgba(120, 140, 165, 0.262) !important;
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
  color: #26303f !important;
}
#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: #dbe2ec !important;
  color: #4a6180 !important;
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
  background: #f4f6fa;
  border: 3px double rgba(74, 97, 128, 0.55);
  border-radius: 0;
  box-shadow: inset 0 0 0 1px rgba(196, 210, 228, 0.7),
    inset 0 0 90px rgba(196, 210, 228, 0.55),
    0 14px 34px rgba(120, 140, 165, 0.21);
  padding: 2em 2.2em 2.2em;
  margin: 0 0 2.2em;
}
#outer #main li.blurb:hover {
  border-color: #4a6180;
  box-shadow: inset 0 0 0 1px rgba(196, 210, 228, 0.9),
    inset 0 0 110px rgba(196, 210, 228, 0.75),
    0 14px 34px rgba(120, 140, 165, 0.245),
    0 0 30px rgba(74, 97, 128, 0.18);
}
#outer #main li.blurb:before {
  position: absolute;
  top: 0.85em;
  left: 1.1em;
  color: rgba(74, 97, 128, 0.75);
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
  color: rgba(74, 97, 128, 0.55);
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.22) !important;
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
  color: #3f6ea3 !important;
}
#outer #main .blurb .required-tags .rating-explicit .text {
  color: #a13340 !important;
  text-shadow: 0 0 14px rgba(161, 51, 64, 0.5) !important;
}
#outer #main .blurb .required-tags .rating-notrated .text,
#outer #main .blurb .required-tags .rating-none .text,
#outer #main .blurb .required-tags .warning-no .text,
#outer #main .blurb .required-tags .category-none .text {
  color: rgba(38, 48, 63, 0.45) !important;
}
#outer #main .blurb .required-tags .warning-yes .text {
  color: #a13340 !important;
}
#outer #main .blurb .required-tags .warning-choosenotto .text {
  color: #4a6180 !important;
}
#outer #main .blurb .required-tags .complete-yes .text {
  color: #4a6180 !important;
}
#outer #main .blurb .required-tags .complete-no .text {
  color: #7a5a72 !important;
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
  color: rgba(74, 97, 128, 0.5) !important;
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
  color: #5e7085 !important;
  text-decoration: none !important;
}
#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: " ❦ " !important;
  font-size: 10px !important;
  letter-spacing: 0.26em !important;
  color: rgba(74, 97, 128, 0.6) !important;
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
  color: #26303f !important;
  border-bottom: 1px solid rgba(74, 97, 128, 0.35) !important;
  padding-bottom: 0.14em !important;
  margin: 0 0 9px 0 !important;
  text-shadow: 0 0 32px rgba(196, 210, 228, 0.9) !important;
}
#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #4a6180 !important;
  text-decoration: none !important;
  border-bottom-color: #4a6180 !important;
  text-shadow: 0 0 20px rgba(74, 97, 128, 0.45) !important;
}
#outer #main .blurb h4.heading a:first-of-type:visited {
  color: #7c8695 !important;
  border-bottom-color: rgba(74, 97, 128, 0.16) !important;
}
#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag,
#outer #main dl.meta dd.fandom,
#outer #main dl.meta dd.fandom a,
#outer #main dl.meta dd.fandom a.tag {
  color: #3f7060 !important;
  font-weight: bold !important;
}
#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-style: normal !important;
  color: #455163 !important;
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
  border-top: 1px solid rgba(74, 97, 128, 0.22) !important;
  text-align: left !important;
}
#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  color: rgba(38, 48, 63, 0.55) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.64em !important;
  line-height: 1.8 !important;
}
#outer #main .blurb dl.stats dd {
  margin-right: 1.5em !important;
  color: #4a6180 !important;
}
dl.meta {
  background: #f4f6fa;
  border: 3px double rgba(74, 97, 128, 0.45);
  border-radius: 0;
  box-shadow: inset 0 0 80px rgba(196, 210, 228, 0.5);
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
  color: #3f6ea3 !important;
  text-decoration: none !important;
}
#outer #main dl.meta dt,
#outer #main dl.meta dt a {
  color: rgba(74, 97, 128, 0.72) !important;
  letter-spacing: 0.16em !important;
}
#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #a13340 !important;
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
  background: #fafbfd !important;
  border: 3px double rgba(74, 97, 128, 0.4) !important;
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
  color: #3f6ea3 !important;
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
  color: #26303f !important;
}
#outer #main dl.meta dd.relationship,
#outer #main dl.meta dd.relationship a,
#outer #main dl.meta dd.relationship a.tag {
  text-transform: none !important;
  font-weight: bold !important;
  color: #26303f !important;
}
#outer #main .blurb .tags li.relationships a[href*="*s*"],
#outer #main dl.meta dd.relationship a[href*="*s*"] {
  border-bottom: 1px solid #4a6180 !important;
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
  color: #5e7085 !important;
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
  color: #5e7085 !important;
}
#outer #main .blurb .tags li.warnings,
#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #a13340 !important;
  text-transform: lowercase !important;
  font-weight: bold !important;
}
#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #a13340 !important;
  text-transform: none !important;
  font-weight: bold !important;
}
#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(38, 48, 63, 0.45) !important;
  font-weight: normal !important;
}
#outer #main .blurb .tags li.warnings a.tag[href*="Choose"],
#outer #main dl.meta dd.warning a.tag[href*="Choose"] {
  color: #4a6180 !important;
  font-weight: bold !important;
}
#outer a.tag {
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  color: #3f6ea3 !important;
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
  background: #4a6180 !important;
  color: #eef1f5 !important;
  text-shadow: none !important;
}
.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #f4f6fa;
  color: #26303f;
}
.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: #dbe2ec;
  color: #4a6180;
}
li.added.tag {
  background: rgba(196, 210, 228, 0.45);
  border: 1px solid rgba(74, 97, 128, 0.4);
  border-radius: 0;
  color: #26303f;
}
#workskin {
  width: 100%;
  max-width: 52rem;
  margin: 0 auto 2.5em;
  padding: 1.6rem 3.4vw 3.4rem;
  font-size: 1.22em;
  background: #fafbfd;
  border: 3px double rgba(74, 97, 128, 0.4);
  border-top: none;
  border-radius: 0;
  box-shadow: none;
  box-sizing: border-box;
}
.userstuff {
  line-height: 2;
  color: #313c4d;
}
#workskin .userstuff {
  font-family: "Book Antiqua", "Palatino Linotype", Palatino, "Bookman Old Style", Georgia, serif;
}
.userstuff a {
  color: #4a6180;
  text-decoration: underline;
}
.userstuff blockquote {
  background: rgba(196, 210, 228, 0.35);
  border: none;
  border-left: 3px double #4a6180;
  padding: 1em 1.6em;
  color: #313c4d;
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
  color: rgba(74, 97, 128, 0.65);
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
  color: #4a6180 !important;
  letter-spacing: 0.06em;
  text-shadow: 0 0 26px rgba(196, 210, 228, 0.9);
}
.chapter .title,
.chapter .title a,
.preface .title,
.preface .title a {
  background: none !important;
  background-clip: border-box !important;
  color: #4a6180 !important;
}
.chapter .title:after {
  content: "❦";
  display: block;
  margin: 0.4em auto 0;
  font-size: 0.5em;
  color: rgba(74, 97, 128, 0.55);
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
  color: #4a6180;
  text-shadow: 0 0 24px rgba(196, 210, 228, 0.95),
    0 0 48px rgba(74, 97, 128, 0.25);
}
#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: #eef1f5 !important;
  color: #3f7060 !important;
  border: 1px solid rgba(74, 97, 128, 0.2) !important;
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
  color: #26303f !important;
  border-color: rgba(74, 97, 128, 0.2) !important;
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
  background: rgba(196, 210, 228, 0.3) !important;
  border: none !important;
  border-left: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2em 0 !important;
  padding: 1.2em 1.5em !important;
  color: #3f6ea3 !important;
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
  color: #4a6180 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
}
#outer #main .kudos a,
#outer #main .kudos a:link,
#outer #main .kudos a:visited {
  color: #3f6ea3 !important;
  text-decoration: none !important;
  border: none !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
}
#outer #main .kudos a:hover,
#outer #main .kudos a:focus {
  color: #4a6180 !important;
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
  color: #4a6180 !important;
}
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  border-left: 3px double #4a6180 !important;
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
  background: rgba(244, 246, 250, 0.85) !important;
  border: none !important;
  border-left: 3px double rgba(74, 97, 128, 0.35) !important;
  border-top: 1px solid rgba(74, 97, 128, 0.1) !important;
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
  color: #4a6180 !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 1.1em !important;
  padding: 0 !important;
  margin: 0 0 1rem 0 !important;
}
#outer #main li.comment .byline a {
  color: #4a6180 !important;
}
#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  margin-top: 0.35rem !important;
  color: rgba(38, 48, 63, 0.35) !important;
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
  border: 1px solid rgba(74, 97, 128, 0.55) !important;
  box-shadow: 0 0 0 3px #fafbfd,
    0 0 0 4px rgba(74, 97, 128, 0.3),
    0 0 20px rgba(196, 210, 228, 0.8) !important;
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
  color: #313c4d !important;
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
  border: 1px solid rgba(74, 97, 128, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: rgba(38, 48, 63, 0.45) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.66em !important;
  padding: 0.65em 1.4em !important;
  vertical-align: middle !important;
}
#outer #main .comment .actions .replied,
#outer #main li.comment .replied {
  color: #4a6180 !important;
  border-color: #4a6180 !important;
}
#outer #main .comment .actions label,
#outer #main li.comment .actions label {
  cursor: pointer !important;
}
#outer #main #inbox-filters .indicator {
  display: none !important;
}
#outer #main #inbox-filters label {
  color: #26303f !important;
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
  background: #f4f6fa !important;
  background-image: none !important;
  border-color: rgba(74, 97, 128, 0.2) !important;
  box-shadow: none !important;
}
#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #3f6ea3 !important;
}
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  background: #eef1f5 !important;
  color: #26303f !important;
  border: 1px solid rgba(74, 97, 128, 0.3) !important;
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
  color: #4a6180 !important;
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
  color: #4a6180 !important;
}
.filters .indicator:before {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #4a6180 !important;
  box-shadow: none !important;
}
.filters [type="radio"] + .indicator:before {
  border-radius: 50% !important;
}
.filters [type="checkbox"]:checked + .indicator:before,
.filters [type="radio"]:checked + .indicator:before {
  background: #4a6180 !important;
  background-image: none !important;
  border-color: #4a6180 !important;
  box-shadow: 0 0 12px rgba(74, 97, 128, 0.5) !important;
}
.filters .exclude [type="checkbox"]:checked + .indicator:before {
  background: #a13340 !important;
  background-image: none !important;
  border-color: #a13340 !important;
  box-shadow: 0 0 12px rgba(161, 51, 64, 0.5) !important;
}
.filters,
.filters .expander,
.filters .heading,
.filters legend,
.filters label {
  color: #26303f !important;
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
  background: #f4f6fa !important;
  border: 3px double rgba(74, 97, 128, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 80px rgba(196, 210, 228, 0.5) !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
  color: rgba(38, 48, 63, 0.55) !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
  text-align: right !important;
  color: #4a6180 !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-size: 1.9em !important;
  line-height: 1 !important;
  text-shadow: 0 0 24px rgba(196, 210, 228, 0.9) !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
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
  color: #3f6ea3 !important;
  line-height: 1.8 !important;
}
#outer #main.stats-index .index li a {
  color: #3f6ea3 !important;
  text-decoration: none !important;
}
#outer #main.stats-index .index li a:hover {
  background: #dbe2ec !important;
  color: #4a6180 !important;
}
#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 25px !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: #26303f !important;
  border: none !important;
  border-bottom: 3px double rgba(74, 97, 128, 0.4) !important;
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
  color: rgba(38, 48, 63, 0.55) !important;
}
#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd a,
#outer #main.stats-index .index dl.stats dd {
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  text-transform: none !important;
  font-size: 1.02em !important;
  color: #4a6180 !important;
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
  background: #4a6180 !important;
  color: #eef1f5 !important;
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
  color: #4a6180 !important;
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
  color: #3f6ea3 !important;
  text-decoration: none !important;
}
#outer #main.home .browse p {
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.9 !important;
  color: rgba(38, 48, 63, 0.5) !important;
  max-width: 34em !important;
  margin: 0 0 2.4em 0 !important;
}
#outer #main.home .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  border-top: 3px double #4a6180 !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
}
#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  padding: 1.2em 0 1.2em 3.2em !important;
  background: none !important;
  color: #26303f !important;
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
  color: rgba(74, 97, 128, 0.5) !important;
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
  color: #4a6180 !important;
  text-decoration: none !important;
  text-shadow: 0 0 24px rgba(74, 97, 128, 0.45) !important;
}
#outer #main.home .browse li a:hover:before {
  color: #4a6180 !important;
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
  box-shadow: 0 0 0 3px #eef1f5,
    0 0 0 4px rgba(74, 97, 128, 0.5),
    0 0 24px rgba(196, 210, 228, 0.85) !important;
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
  box-shadow: 0 0 0 2px #eef1f5, 0 0 0 3px rgba(74, 97, 128, 0.5) !important;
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
  color: rgba(38, 48, 63, 0.4) !important;
}
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #4a6180 !important;
  font-weight: bold !important;
}
#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(74, 97, 128, 0.2) !important;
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
  color: #455163 !important;
  font-style: italic !important;
}
#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  width: 100% !important;
  margin: 2rem 0 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border-top: 3px double #4a6180 !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
  color: rgba(38, 48, 63, 0.45) !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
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
  color: #26303f !important;
  text-decoration: none !important;
  border: none !important;
  font-size: 1.15em !important;
}
#outer #main.subscriptions-index dl.subscription.index dt a:hover {
  color: #4a6180 !important;
  text-decoration: underline !important;
}
#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(38, 48, 63, 0.45) !important;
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
  border-bottom: 3px double #4a6180 !important;
}
#outer #main.works-navigate h2.heading:after {
  content: none !important;
}
#outer #main.works-navigate h2.heading a {
  color: #4a6180 !important;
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
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
  margin: 0 !important;
  padding: 1em 0 !important;
}
#outer #main.works-navigate ol.chapter.index li a {
  color: #26303f !important;
  text-decoration: none !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  font-size: 1.05em !important;
}
#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #4a6180 !important;
  text-decoration: underline !important;
}
#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: rgba(38, 48, 63, 0.35) !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
}
th,
thead td {
  background: transparent;
  color: #4a6180;
  border-bottom: 3px double #4a6180;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  font-size: 0.66em;
  font-weight: normal;
}
td {
  background: transparent;
  border-bottom: 1px solid rgba(74, 97, 128, 0.12);
  color: #26303f;
}
.listbox {
  background: transparent;
  border: 1px solid rgba(74, 97, 128, 0.2);
  border-radius: 0;
  box-shadow: none;
}
.listbox .heading {
  color: #4a6180;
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
  color: rgba(38, 48, 63, 0.5);
}
.pagination {
  text-align: center;
}
.pagination a {
  color: #3f6ea3;
}
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  display: inline-block !important;
  background: #4a6180 !important;
  background-image: none !important;
  border: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: 0 0 20px rgba(74, 97, 128, 0.4) !important;
  color: #eef1f5 !important;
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
  background: rgba(196, 210, 228, 0.3) !important;
  background-image: none !important;
  color: #26303f !important;
  border: none !important;
  border-left: 3px double #4a6180 !important;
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
  color: #26303f !important;
}
#outer #main .notice a,
#outer #main .notes a,
#outer #main .footnote a {
  color: #4a6180 !important;
}
#outer .caution,
#outer #main .caution,
#outer #main .flash.caution {
  background: rgba(74, 97, 128, 0.12) !important;
  background-image: none !important;
  color: #26303f !important;
  border: none !important;
  border-left: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}
#outer .error,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .flash.error,
#outer #main .flash.alert {
  background: rgba(161, 51, 64, 0.16) !important;
  background-image: none !important;
  color: #8a2b36 !important;
  border: none !important;
  border-left: 3px solid #a13340 !important;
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
  background: #f4f6fa !important;
  color: #26303f !important;
  border: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: 0 24px 70px rgba(120, 140, 165, 0.28) !important;
}
#outer #tos_prompt a {
  color: #4a6180 !important;
  text-decoration: underline !important;
}
#outer #main select option {
  background: #f4f6fa;
  color: #26303f;
}
#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #f4f6fa !important;
  background-image: none !important;
  border-color: rgba(74, 97, 128, 0.2) !important;
  box-shadow: none !important;
}
#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #26303f !important;
  background: transparent !important;
  border: none !important;
}
#outer .mce-ico {
  filter: brightness(0%) invert(25%) !important;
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
  border: 1px solid rgba(74, 97, 128, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: 0 0 0 3px #eef1f5, 0 0 24px rgba(196, 210, 228, 0.8) !important;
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
  filter: brightness(0%) invert(25%) !important;
}
#footer {
  position: relative;
  background: #eef1f5;
  color: rgba(38, 48, 63, 0.4);
  border-top: 3px double rgba(74, 97, 128, 0.3);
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
  color: rgba(74, 97, 128, 0.4);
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
  color: rgba(38, 48, 63, 0.4) !important;
  font-family: "Book Antiqua", "Palatino Linotype", Georgia, serif !important;
  letter-spacing: 0.03em !important;
  font-size: 0.8em !important;
  line-height: 2 !important;
}
#footer a:hover,
#footer a:focus {
  background: transparent !important;
  color: #4a6180 !important;
}
#footer .heading,
#footer h3.heading,
#footer h4.heading {
  color: #4a6180 !important;
  font-family: "Copperplate Gothic Light", Copperplate, Optima, "Trebuchet MS", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border-bottom: 1px solid rgba(74, 97, 128, 0.15) !important;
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
  color: rgba(38, 48, 63, 0.4) !important;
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
  color: #4a6180 !important;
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
  box-shadow: 0 0 0 2px #eef1f5, 0 0 0 3px rgba(74, 97, 128, 0.5) !important;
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
  color: #4a6180 !important;
  border: none !important;
  border-bottom: 3px double rgba(74, 97, 128, 0.4) !important;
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
  color: #4a6180 !important;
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
  border: 1px solid #4a6180 !important;
  border-radius: 0 !important;
  background: #fafbfd !important;
  background-image: none !important;
  box-shadow: inset 0 0 8px rgba(196, 210, 228, 0.6) !important;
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
  background: #4a6180 !important;
  background-image: none !important;
  border-color: #4a6180 !important;
  box-shadow: 0 0 12px rgba(74, 97, 128, 0.5) !important;
}
#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 1px !important;
  left: 4.5px !important;
  width: 3px !important;
  height: 7px !important;
  border: solid #eef1f5 !important;
  border-width: 0 2px 2px 0 !important;
  border-radius: 0 !important;
  transform: rotate(45deg) !important;
}
#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked {
  background: #a13340 !important;
  border-color: #a13340 !important;
  box-shadow: 0 0 12px rgba(161, 51, 64, 0.5) !important;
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
  color: #26303f !important;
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
  border-color: rgba(74, 97, 128, 0.2) !important;
  box-shadow: none !important;
  color: #26303f !important;
}
#outer #main form dt,
#outer #main form dt label,
#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main form .required,
#outer #main .post dt {
  color: rgba(74, 97, 128, 0.8) !important;
}
#outer #main form .heading,
#outer #main form h3,
#outer #main form h4,
#outer #main .post .heading {
  background: transparent !important;
  background-image: none !important;
  color: #4a6180 !important;
  border-color: rgba(74, 97, 128, 0.3) !important;
  box-shadow: none !important;
  font-family: Luminari, Herculanum, Castellar, "Felix Titling", "Academy Engraved LET", "Bodoni MT", Didot, Georgia, serif !important;
  font-weight: normal !important;
}
#outer #main form li.added.tag,
#outer #main li.added.tag {
  background: rgba(196, 210, 228, 0.45) !important;
  border: 1px solid rgba(74, 97, 128, 0.4) !important;
  border-radius: 0 !important;
  color: #26303f !important;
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
  background: #fafbfd !important;
  background-image: none !important;
  color: #26303f !important;
  border: 1px solid rgba(74, 97, 128, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: inset 0 2px 10px rgba(120, 140, 165, 0.21) !important;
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
  border-top: 1px solid rgba(74, 97, 128, 0.18) !important;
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
  border: 1px solid rgba(74, 97, 128, 0.28) !important;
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
  color: rgba(38, 48, 63, 0.5) !important;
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
  background: rgba(161, 51, 64, 0.16) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px solid #a13340 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #8a2b36 !important;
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
  border-color: #a13340 !important;
  box-shadow: inset 0 2px 10px rgba(120, 140, 165, 0.21) !important;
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
  border-color: #4a6180 !important;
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
  background: rgba(196, 210, 228, 0.26) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  width: 100% !important;
  max-width: 52rem !important;
  margin: 1.6em auto !important;
  padding: 1.2em 1.7em !important;
  box-sizing: border-box !important;
  color: #313c4d !important;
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
  color: #4a6180 !important;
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
  color: #313c4d !important;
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
  color: #4a6180 !important;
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
  border-color: rgba(74, 97, 128, 0.28) !important;
}
#outer #main .chapter .title a,
#outer #main .preface .title a {
  border-bottom-color: rgba(74, 97, 128, 0.45) !important;
}
#outer #main ol.comment.index li.comment,
#outer #main .index li.comment,
#outer #main .inbox li.comment,
#outer #main li.comment:nth-of-type(odd),
#outer #main li.comment:nth-of-type(even),
#outer #main li.comment {
  background: rgba(244, 246, 250, 0.85) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px double rgba(74, 97, 128, 0.35) !important;
  border-top: 1px solid rgba(74, 97, 128, 0.1) !important;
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
  border: 3px double #4a6180 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 14px rgba(196, 210, 228, 0.55) !important;
  color: #4a6180 !important;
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
  background: #4a6180 !important;
  color: #eef1f5 !important;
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
  background: #eef1f5 !important;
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
  background: transparent !important;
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
}