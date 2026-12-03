# Resort Organizer — Privacy Policy

Static privacy policy page for the Resort Organizer iOS app, served with GitHub Pages.

## Publishing

1. Commit and push `index.html` to `main`.
2. GitHub → Settings → Pages → Source: **Deploy from a branch** → Branch `main`, folder `/ (root)`.
3. The page goes live at:

   `https://benjamincarter3.github.io/shorelines-privacy-ResortOrgan/`

## Where the URL is used

- App Store Connect → App Privacy → **Privacy Policy URL**
- In-app Settings link — set in `CMModels.swift` (`CMLinks.privacy`), which currently points at `https://maxmahala.dev/casino-trips/privacy`

## What the policy states

The app collects nothing and sends nothing off the device. Keep the page in step with the binary:

- no accounts, no servers, no analytics, advertising, attribution or crash reporting
- trips, plan entries, hand-entered contacts, catalogue selections and settings stored in the app sandbox
- attached photos written to the app's own `Documents/CMPhotos` folder
- camera and photo-library permission used only for attaching images
- share sheet exports and QR codes generated on device
- no in-app purchases or subscriptions

If any of that changes, update `index.html` and the date at the top of the page before the new version ships.

## Also needed for App Store Connect

A support page (support URL) is a separate requirement and is not in this repo yet.
