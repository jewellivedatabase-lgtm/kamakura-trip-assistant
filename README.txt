KAMAKURA SMART TRIP — 30 DECEMBER 2026

index.html is the iPhone-friendly GPS trip companion.
kamakura_mymaps_import.csv is for Google My Maps.

To use GPS on iPhone Safari, host index.html on an HTTPS static site (for example GitHub Pages or Netlify). Opening a local file may not allow geolocation. Open the HTTPS page in Safari, allow location access, and tap Start Trip.

The Start button opens Google Maps directions from the supplied Kotobuki Flower Home address to Kita-Kamakura Station using public transport. Google Maps chooses current station access and transfer details. At each stop, return to the companion; it can announce the next stop and detect arrival while Safari remains open.

For a full overview map, go to https://www.google.com/mymaps, create a map, click Import, upload kamakura_mymaps_import.csv, and select Address as the location column and Place as the title column.

Limitations: iOS may suspend GPS/speech when Safari is backgrounded or the phone is locked. This is a browser companion, not a native background-navigation app. Google Maps navigation and train service details must be checked live on the travel day. Planned times are estimates.
