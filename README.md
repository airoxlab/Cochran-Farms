# Cochran Farms

Single-page website for Cochran Farms, a Knox County, Ohio family farm (based in Centerburg) that runs three self-serve, honor-system barns open 24/7 selling grass hay, alfalfa hay, straw and deer corn, with firewood and fall pumpkins at Centerburg.

- **Phone:** (740) 627-1135 (call or text)
- **Address (lead / featured barn):** 7820 Prospect Rd, Fredericktown, OH 43019, "the barn on 229" (opened March 2026)
- **Other barns:** 5537 Columbus Rd, Centerburg, OH 43011 (home base) · 18745 Coshocton Rd, Mount Vernon, OH 43050 (deer corn)
- **Hours:** self serve, 24/7
- **Email:** none found
- **Facebook:** https://www.facebook.com/100057494767595

## Structure

- `index.html`: the complete site (inline CSS/JS, no build step). Barn red / sun-cured hay gold / cream palette, Unbounded + Geist + Geist Mono. Light and dark themes, sticky blurred header, ticker strip, bento product grid, scroll reveals (off for reduced motion), mobile call/text bar. Sendra tracking added with `sendra-track.py`.
- `img/`: the farm's own photos from its Google listing and Facebook page (Fredericktown barn, round bales, hay cutting, branded deer corn bag and boxes, barn interiors, firewood, pumpkins). Resized to max 1400px.

## Sections

1. Hero: Fredericktown barn photo, "Hay, straw & deer corn. Self serve, 24/7", offer pills
2. Ticker strip
3. What we sell: bento grid (hay & alfalfa, deer corn, straw, 24/7, round bales & delivery, firewood, fall pumpkins)
4. How it works: three steps plus the official payment (Venmo impersonation) note
5. Our farm: Facebook intro quoted verbatim, hay-making photos
6. Three barns: Fredericktown (featured), Centerburg, Mount Vernon
7. Reviews: 5.0 from 13 Google reviews (Centerburg listing), five verbatim excerpts
8. Gallery
9. FAQ
10. Contact: phone, text, address, Facebook, embedded map

## Data sources

Name, addresses, phone, hours and category from the Google listings; product list and "We deliver" from the barn signs; intro, barn opening date, payment methods, round bales on request, firewood at Centerburg only, the 50 lb deer corn bags and the Nov 2026 Venmo scam warning from the farm's Facebook page. Review excerpts are verbatim from Google (Centerburg). Old published prices ($9 deer corn, $7 straw, $5 firewood, 2023 to 2025) are deliberately left off; the site says to call for current pricing. No Venmo handle or QR code is shown. No owner names, founding year, bale sizes, delivery area or fees were invented. Barn attribution of the timber-barn and pumpkin photos to Centerburg is inferred. Same-named farms in GA, NY, KY and WV were excluded.

Open `index.html` in a browser, or deploy the folder as-is to any static host.
