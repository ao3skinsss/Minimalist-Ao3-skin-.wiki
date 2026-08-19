```css

#outer #main .module,
#outer #main .primary.header,
#outer #main .primary.header.module {
  float: none !important;
  width: auto !important;
}
 
/* keeps the header's own right-floated buttons inside it */
#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
}