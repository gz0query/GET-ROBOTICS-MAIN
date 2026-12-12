# Get Robotics admin sync — how publishing works

## Which site this admin publishes to

- This repository (`GET-ROBOTICS-MAIN`) deploys to the Vercel project
  `get-robotics-main`, live at **https://get-robotics-main.vercel.app**.
- The branded domain **get-robotics.gzoquery.com.ng** still points at the
  older Vercel project `get-robotics` (repository `gz0query/get-robotics`).
  That older site has no `admin.html` and uses a different Firebase
  project, so anything published here will never appear there.
- To make the branded domain serve this site: in Vercel, move the domain
  `get-robotics.gzoquery.com.ng` from the `get-robotics` project to the
  `get-robotics-main` project. That is a Vercel settings change, not a
  code change — review it separately before doing it.

## Upload flow (this repo)

1. `admin.html` loads `app.js`; signing in checks the account against the
   admin allowlist in `firebase-config.js` plus the
   `getrobotics_settings/admins` document. The account email must be
   verified.
2. Products, videos and flyers write to Firestore collections
   `getrobotics_products`, `getrobotics_videos`, `getrobotics_updates`.
   Images are compressed in the browser (max ~180 KB) and stored as data
   URLs inside the Firestore document — Firebase Storage is not used.
3. Every public page subscribes with `onSnapshot` in `connectFirestore()`
   (`app.js`) and re-renders products, videos, flyers, hero slides and
   settings live. Public reads are allowed by `firestore.rules`; writes
   require an admin account.
4. After a write, the admin now reads the document back from Firestore
   and only reports "verified live" when the fields the main page needs
   are present. If the write fails, the admin list rolls back instead of
   showing the item as published in this browser only.

## Why uploads used to "sometimes" not appear

- New products saved no `featuredRank`, and the storefront defaulted them
  to rank 1000 behind the built-in catalog (ranks 1–12). The homepage
  shows only 4 featured products, so new products appeared on
  `shop.html` but never on the main page. Fixed: cloud products default
  to rank 0, newest first within a rank, and the admin form saves
  `featuredRank: 0` for new products.
- Products, videos or flyers missing an image/thumbnail were silently
  skipped by the renderers. Fixed: they now render with a placeholder
  image (products/flyers) or the video's own first frame (videos).
- The admin list is cache-first (localStorage). A failed cloud write
  still showed in the admin list, so it looked published while the main
  page — which reads only Firestore — never received it. Fixed with
  rollback + read-back verification above.
- If a live collection fails to load on a public page, the page now
  shows a notice instead of silently falling back to the built-in
  catalog.

## Before relying on this in production

- Confirm the deployed Firestore rules match `firestore.rules` in this
  repo. Rules in the repo do not deploy themselves; deploy with
  `firebase deploy --only firestore:rules` or paste them in the Firebase
  console, then test one upload of each type.
- Keep co-admin emails in `getrobotics_settings/admins` lowercase and
  use verified accounts; the rules compare the verified token email.
- Test checklist: add a product (check homepage top 4 + shop), add a
  video without a thumbnail, add a flyer with "Display in Top Hero
  Slider" on and off, toggle stock, delete one entry, and confirm each
  change on a second browser/device with no admin login.
