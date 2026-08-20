```css

#outer #main li.blurb,
#outer #main li.blurb.group,
#outer #main .listbox .index li.blurb,
#outer #main .listbox .index li.blurb.group,
#outer #main .index li.blurb,
#outer #main .index li.blurb.group {
  box-sizing: border-box !important;
  position: relative !important;
  margin: 0 0 1.1em !important;
  padding: 1.7em 1.9em !important;
  background: rgba(255, 216, 186, 0.92) !important;
  border: none !important;
  border-radius: 14px !important;
  box-shadow: 0 1px 14px rgba(95, 48, 10, 0.09) !important;
}

#outer #main li.work.blurb > .header.module,
#outer #main li.bookmark.blurb > .header.module,
#outer #main li.series.blurb > .header.module {
  position: static !important;
}

#outer #main li.blurb > .header.module .datetime,
#outer #main li.blurb .datetime {
  top: 27px !important;
  right: 30px !important;
}

#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime {
  top: 27px !important;
  right: 30px !important;
}

#outer #main ol.index,
#outer #main ul.index {
  margin-left: 0 !important;
  padding-left: 0 !important;
  list-style: none !important;
}