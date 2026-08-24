```css

#outer #main .blurb ul.tags a.tag[href],
#outer #main .blurb h5.fandoms a.tag[href],
#outer #main dl.meta dd.tags a.tag[href],
#outer #main dl.meta dd.fandom a.tag[href],
#outer #main ul.tags li a.tag[href] {
  display: inline-block !important;
  background: rgba(255, 255, 255, 0.4) !important;
  background-image: none !important;
  border: none !important;
  border-radius: 5px !important;
  box-shadow: none !important;
  padding: 0.22em 0.7em !important;
  margin: 0 0.1em 0.2em 0 !important;
  line-height: 1.5 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb ul.tags li,
#outer #main dl.meta dd ul.commas li {
  white-space: nowrap !important;
}

#outer #main .blurb ul.tags li a.tag[href],
#outer #main dl.meta dd ul.commas li a.tag[href] {
  white-space: normal !important;
}

#outer #main .blurb ul.tags a.tag[href]:hover,
#outer #main .blurb h5.fandoms a.tag[href]:hover,
#outer #main dl.meta dd.tags a.tag[href]:hover,
#outer #main dl.meta dd.fandom a.tag[href]:hover,
#outer #main ul.tags li a.tag[href]:hover {
  background: rgba(255, 255, 255, 0.4) !important;
  text-decoration: none !important;
}

#outer #main .blurb ul.required-tags .rating-general-audience:after,
#outer #main .blurb ul.required-tags .rating-teen:after,
#outer #main .blurb ul.required-tags .rating-mature:after,
#outer #main .blurb ul.required-tags .rating-explicit:after,
#outer #main .blurb ul.required-tags .rating-notrated:after,
#outer #main .blurb ul.required-tags .rating-none:after,
#outer #main .blurb ul.required-tags .category-gen:after,
#outer #main .blurb ul.required-tags .category-het:after,
#outer #main .blurb ul.required-tags .category-slash:after,
#outer #main .blurb ul.required-tags .category-femslash:after,
#outer #main .blurb ul.required-tags .category-multi:after,
#outer #main .blurb ul.required-tags .category-other:after,
#outer #main .blurb ul.required-tags .warning-yes:after,
#outer #main .blurb ul.required-tags .warning-choosenotto:after,
#outer #main .blurb ul.required-tags .complete-yes:after,
#outer #main .blurb ul.required-tags .complete-no:after {
  display: inline-block !important;
  background: rgba(255, 255, 255, 0.4) !important;
  border-radius: 5px !important;
  padding: 0.45em 0.75em 0.4em !important;
  text-indent: 0.24em !important;
  line-height: 1.2 !important;
  vertical-align: middle !important;
}

#outer #main li.blurb ul.required-tags li {
  margin: 0 0.4em 0.35em 0 !important;
  line-height: 1.2 !important;
}