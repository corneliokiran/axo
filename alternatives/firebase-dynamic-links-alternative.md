# Firebase Dynamic Links alternative: AXO smart app links

Google shut down Firebase Dynamic Links (FDL) on 25 August 2025. Existing `page.link` and custom-domain Dynamic Links stopped resolving. Apps, campaigns and QR codes that still point at them need a replacement.

## What AXO covers

| FDL feature | AXO |
|---|---|
| Open the app if installed | Yes: smart app links (Universal Link, App Link or URI scheme) |
| Send to the right store otherwise | App Store, Google Play, Huawei AppGallery and Samsung Galaxy Store |
| Web fallback | Yes |
| Deferred deep linking (right screen on first launch) | Pro and above, with install attribution (exact on Google Play via install referrer, estimated on iPhone) |
| SDK required | No SDK for routing |
| QR codes | Dynamic QR per link; change the destination without reprinting |
| Analytics | Clicks by day, referrer, device, country and app store; CSV export |

## What does not carry over

- `page.link` and custom-domain addresses. AXO links always use axo.nz; AXO does not offer custom domains.
- Social preview fields (`st`, `sd`, `si`): set Open Graph tags on your destination page instead.
- Ad-network attribution: neither FDL nor AXO is a mobile measurement partner.

## Parameter mapping

- `link` / `ofl` → the link's destination (web fallback)
- `apn` → Android package
- `isi` → App Store link `https://apps.apple.com/app/id<isi>`
- `afl` / `ifl` → Google Play and App Store links
- `utm_*` → tags on the destination URL (Pro and above pass them to the app with a deferred match)

## Cost

Free plan: 10 smart app links and 50 short links. Pro: $9/month for 100 smart app links with deferred deep linking.

## Links

- Step-by-step migration guide: https://axo.nz/learn/firebase-dynamic-links-alternative
- AXO vs Firebase Dynamic Links: https://axo.nz/compare/firebase-dynamic-links
- Check your apple-app-site-association and assetlinks.json files (free): https://axo.nz/tools/universal-links-validator
- Create a free account: https://axo.nz/sign-in
