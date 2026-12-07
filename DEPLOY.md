# DEPLOY — Back Home Thrift Shop (back-home-thrift-shop)

Built 2026-12-07, card t_c58d1530. Template v2, 10 pages (8 core + /404 + /thanks).

## Live topology
- Project: onsmalltalk-fleet-4 `feec1b5b-1971-4b1d-8103-4629b9fc300b` (co-host shell, NOT a per-site project)
- Service: `38c0085f-3fca-4db9-a035-705ffc0f0897` "back-home-thrift-shop"
- Domain: `back-home-thrift-shop-demo.up.railway.app` (domain id `4271946a-409e-46c6-831a-b5be7ced42ab`; production host slug kept as-is, -demo is the pitch host)
- Repo: https://github.com/gnaritas/back-home-thrift-shop (public), branch main, commit `3d75fc4`
- Final container: `91739e49` (SUCCESS redeploy 2026-12-07T19:25:30Z, after BREVO_API_KEY var set; prior deploy `d406417f` REMOVED)
- Bookkeeping: lane.db deploys+service rows via sites_agency_state.py (export 167 slugs, verify IDENTICAL x5)

## Stack
- railpack.json provider `node` + startCommand `node server.js` (staticfile auto-detect trap avoided)
- server.js: canonical funnel lineage (backbone-farmhouse-kitchen-thomas clone) — OPEN/CLICK/CONTACT bare-console lines, URLSearchParams token parse, x-robots-tag on every response, Brevo HTTP v3 relay (htmlContent/textContent), 20KB body cap, /healthz, 404 handler
- public/: 16 files, max page weight 14.8 KB, palette paper/pine/marigold, Georgia serif
- BREVO_API_KEY: railway variable set from ~/.hermes/secrets/brevo_smtp_key.txt line 2 (xkeysib slice), fingerprint prefix cffe2fd40342

## Proofs on container 91739e49 (2026-12-07)
- _verify.py: PASS — 10 pages, unique titles, footer identical, sitemap+pixel present, maxweight 14.8 KB, 0 FAILs
- Curl walk: 15 paths — all 200 (except /nope-404 -> 404), x-robots-tag: noindex,nofollow on EVERY response, correct content types
- Funnel: /open?t=back-home-thrift-shop-fleetcheck -> 200 image/gif 43B; utm GET -> CLICK line; POST /contact -> 303 /thanks; logs show OPEN/CLICK/CONTACT canonical JSON lines + MAILSENT <20261207.86833931242@smtp-relay.mailin.fr>
- Render-sweep: PASS — 10 pages x 2 viewports (1280/390), 20 shots, zero overflow, no console errors; vision battery 4 calls (2 sheets + 2 full-res): mobile CLEAN, desktop 2 sheet claims DISPROVED by rect probe (home grid 6x192px identical both pages; two-box pair 501/501 equal), home+contact full-res CLEAN. Shots: shots/ (20 PNG) + sheet_desktop.jpg/sheet_mobile.jpg in scratch mirror
- Titles/NAP on wire: phone (720) 404-7274, email bettypearson03@gmail.com, hours Thu-Sat 10-3, address 9161 FM 1998 off Harkins Lane (ZIP OMITTED — see FACTS.md)

## Photos
- ZERO own photos: GBP harvest = HOMONYM (receipt detail_name "Back Home Collection" = DeRidder LA shop; 5 interior shots, no signage) — receipt kept at photos/photos_receipt.json, do not inject
- No FB/IG (SERP 12-07). Gallery card t_f7335d83 blocked needs_input (owner-supplied)
- Press photos (13 exterior ribbon-cutting, audited, signage legible, store15 watermark): photos/press/ — fast-path candidate only with owner okay
- t1 seat t_e2b7a992 parked 2026-12-14T07:30:00-06:00 (photos gate re-check at wake)

## Gotchas carried
- Redeploy wipes container log history — funnel proofs must fire on the FINAL container
- `railway up` in this dir needs -d -y (fleet shell); service creation only via GraphQL serviceCreate
- railway domain update --domain <host> <domain-id> positional
- No ZIP in NAP by design: article prints none; OSM street-level 75672 vs aggregators 75692 (Waskom-attributed) conflict; USPS unreachable. Owner adds canonical ZIP post-launch (FACTS.md table)
