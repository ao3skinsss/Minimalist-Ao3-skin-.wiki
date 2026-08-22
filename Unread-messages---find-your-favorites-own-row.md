```css

#outer #main .splash { display: flex !important; flex-wrap: wrap !important; }
  #outer #main .splash > * { flex: 0 0 100% !important; width: 100% !important; float: none !important; }
  #outer #main .splash .favorite,
  #outer #main .splash .latest.messages,
  #outer #main .splash .random.readings {
    flex: 0 0 100% !important; width: 100% !important; max-width: 100% !important;
    float: none !important; clear: both !important;
    padding-right: 0 !important; margin: 0 0 2.5em 0 !important;
  }
}