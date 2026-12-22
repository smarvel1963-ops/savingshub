# Savings Hub
Save path: C:/MarvelApps/savingshub/README.md

Live (once pushed): https://smarvel1963-ops.github.io/savingshub/ - a Marvel Corp Hub family app, built from Scott's design package of 2026-12-21
(C:/MarvelApps/docs/new_apps/from_scott_2026-12-21/savings_hub/).

This repo is Savings Hub's OWN shell: index.html, manifest.json, icons, sw.js and privacy.html. The app itself is the shared Hub engine in the Day Hub repo,
run with window.DH_MODE = "savings" plus savings.js (data, money in cents, unit prices, reminders, taps), savingspages.js (every page) and savingstiles.css
(the look, loaded only here).

- Honest numbers: "Recorded savings" counts only savings the person records (the price they would have paid minus what they paid). Offers, coupons,
  goals and pending cashback are kept apart and never added to it.
- No store, coupon, cashback or deal feeds and no scraping: every price is one the person typed or photographed. No bank connection: bills and
  subscriptions are the person's own entries; "how to cancel" is their own note, the app never cancels anything.
- Own data on the phone (savingshub.v1, S.sv); photos in IndexedDB (savingshub.photos), never in the backup, emptied by Erase.
- No prices and no payment for the app itself (Scott's call).
- Icons: made by C:/MarvelApps/docs/new_apps/savings_hub/make_savings_folder.py.
- Release order: push THIS repo first (and turn on GitHub Pages), then the Day Hub repo; then go_live_lists.py puts it on every list of our apps.
- Tests: the Day Hub repo (python tests/test_savings.py; plus tests/run_tests.py for the whole engine).
