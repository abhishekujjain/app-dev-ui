# Android app discovery and SEO checklist

Website search engine optimization is different from Google Play App Store Optimization (ASO). The HTML files in this repository can help Google Search discover the official landing pages, but **changing this repository cannot directly change Google Play listings or guarantee placement in Play search**.

## Canonical app pages

| Android app | Main website page | Google Play package |
| --- | --- | --- |
| GPS Camera - Geo Stamp | https://www.intelligentmind.online/geo-camera-map.html | `online.intelligentmind.gpscamera` |
| Local Map | https://www.intelligentmind.online/local-map.html | `online.intelligentmind.localplacesmap` |
| Digital Compass | https://www.intelligentmind.online/digital-compass.html | `online.intelligentmind.compass` |
| Latitude Longitude | https://www.intelligentmind.online/lat-long.html | `online.intelligentmind.latlong` |
| Local Weather：Weather Forecast | https://www.intelligentmind.online/mausam.html | `online.intelligentmind.mausam` |
| ABC Kids Learn | https://www.intelligentmind.online/abc-kids-learn.html | `online.intelligentmind.alphabetskids` |
| Ludo Champs Game | https://www.intelligentmind.online/ludo-champs-game.html | `online.intelligentmind.ludogame` |

Older aliases now use immediate HTML redirects with a canonical link and a visible fallback. GitHub Pages does not provide configurable HTTP 301 redirects for these files. They are excluded from the sitemap and internal navigation.

## Google Play Console checklist (manual)

1. Verify **production availability, countries, device support, intended audience and policy status** of each app. A public website alone does not make apps searchable in Google Play.
2. Review **Grow users > Store presence > Main store listing**. Provide an accurate, readable title, short description, full description, correct category and clear screenshot captions that reflect real app functionality.
3. Use relevant terms naturally, e.g. GPS photo stamp, nearby places, compass, GPS coordinates, local weather forecast, ABC phonics and offline Ludo, without stuffing keywords or claiming features the app does not provide.
4. Check localized listings, graphic assets, Android vitals, crash rates, reviews and engagement. Use Play Store listing experiments where supported.
5. Monitor Google Play acquisition from Search using Play Console performance reports. Rank varies by device, location, search terms and other factors.

## Google Search Console checklist (manual)

1. Verify the `https://www.intelligentmind.online/` property and submit `https://www.intelligentmind.online/sitemap.xml`.
2. Use URL Inspection on the seven canonical landing pages to inspect indexing and Google-selected canonicals. Request indexing where appropriate; Google decides indexing.
3. Test SoftwareApplication structured data using Google's Rich Results Test. Do not manufacture ratings or reviews.
4. Confirm HTTPS, canonical host redirects, robots.txt, sitemap responses and each package's actual Play Store URL after deployment.
5. Compare Search Console impressions, CTR, branded queries and nonbranded queries over several weeks. Change sitemap lastmod only for significant page updates.

Official references:
- https://support.google.com/googleplay/android-developer/answer/4448378
- https://support.google.com/googleplay/android-developer/answer/9898842
- https://support.google.com/googleplay/android-developer/answer/9958766
- https://developers.google.com/search/docs/appearance/structured-data/software-app

## Store listing drafts (English)

See [PLAY-STORE-LISTINGS.md](PLAY-STORE-LISTINGS.md) for seven prepared listings. Website names currently match the observed public store titles; update them after any proposed title changes are published. Search terms are hypotheses, not measured search volume or guaranteed ranks. No private console changes have been made by this PR.
