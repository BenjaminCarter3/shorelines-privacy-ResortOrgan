# Casino Trips — site

Static marketing and privacy site for the Casino Trips iOS app, served with GitHub Pages.

```
index.html          landing page with iPhone screenshots
privacy/index.html  privacy policy  →  /privacy
assets/*.webp       app screenshots (620px wide, ~300 KB total)
```

## Publishing

1. Commit and push to `main`.
2. GitHub → Settings → Pages → Source: **Deploy from a branch** → Branch `main`, folder `/ (root)`.
3. Live URLs:

   - `https://benjamincarter3.github.io/shorelines-privacy-ResortOrgan/`
   - `https://benjamincarter3.github.io/shorelines-privacy-ResortOrgan/privacy`

   The policy sits in `privacy/index.html`, so the clean `/privacy` path resolves without a file extension.

## Where the URLs are used

- App Store Connect → App Privacy → **Privacy Policy URL** → the `/privacy` URL above
- App Store Connect → **Support URL** → the root URL above (the landing page carries the contact address)
- In-app Settings links — `CMLinks.privacy` and `CMLinks.support` in `CMModels.swift`, which must be pointed at the two URLs above

Contact address on both pages: `senjamin94@icloud.com`.

## Screenshots

Taken on iPhone 18 Pro (1206×2622), resized to 620px wide and converted to WebP. Three screens from the original set are not published here, because the hero image in them shows the real signage and logo of an operating casino.

To swap a screenshot: drop a new 620px-wide WebP into `assets/` under the same name.

## What the policy states

The app collects nothing and sends nothing off the device. Keep the page in step with the binary:

- no accounts, no servers, no analytics, advertising, attribution or crash reporting
- trips, plan entries, hand-entered contacts, catalogue selections and settings stored in the app sandbox
- attached photos written to the app's own `Documents/CMPhotos` folder
- camera and photo-library permission used only for attaching images
- share sheet exports and QR codes generated on device
- no in-app purchases or subscriptions

If any of that changes, update `privacy/index.html` and the date at the top of the page before the new version ships.
