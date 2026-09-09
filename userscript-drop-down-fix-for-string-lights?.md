```css

#outer#outer :is(#main, #dashboard)
  :is(.menu, .expandable, .secondary, li.download ul, li.chapter ul):is(
    [hidden], [aria-hidden="true"], [aria-expanded="false"],
    [data-open="false"], [data-state="closed"],
    [class*="hidden" i], [class*="closed" i], [class*="collaps" i],
    .invisible, .d-none
  ):not(.narrow-shown) {
  display: none !important;
}

#outer#outer :is(#main, #dashboard)
  :is([hidden], [aria-hidden="true"], [class*="closed" i], [class*="collaps" i]):not(.blurb)
  > :is(.menu, .expandable, .secondary),
#outer#outer :is(#main, #dashboard)
  :is([aria-expanded="false"], [data-open="false"], [data-state="closed"])
  + :is(.menu, .expandable, .secondary) {
  display: none !important;
}

#outer#outer :is(#main, #dashboard)
  :is(.menu, .expandable, .secondary)[style*="height"] {
  overflow: hidden !important;
}