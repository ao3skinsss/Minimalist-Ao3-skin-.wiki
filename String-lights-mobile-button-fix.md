```css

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

#outer #main .blurb h4.heading a[href*="/users/"][href$="/gifts"] {
  margin-left: 0.35em !important;
}

#outer #main .blurb h4.heading a[href*="/users/"][href$="/gifts"]:before {
  content: "for " !important;
  font-size: 13.5px !important;
  font-style: italic !important;
  color: rgba(233, 226, 208, 0.4) !important;
}

#outer #main .blurb h4.heading a[href$="/gifts"] + a[href$="/gifts"] {
  margin-left: 0 !important;
}

#outer #main .blurb h4.heading a[href$="/gifts"] + a[href$="/gifts"]:before {
  content: ", " !important;
}