```css

#outer #main ol.work.index,
#outer #main ol.bookmark.index,
#outer #main ol.reading.work.index,
#outer #main ol.comment.index,
#outer #main ol.index:has(> li.blurb) {
  grid-template-columns: 1fr !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.blurb:not(.short):not(.bookmark) {
  grid-column-start: 1 !important;
  grid-column-end: 2 !important;
}