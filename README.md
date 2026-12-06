# 🫀 CholesApp

A single-page, mobile-first knowledge app for people whose cholesterol or blood sugar is creeping up but who are **not yet on medication**.

## Features
- **💡 Today** – rotating daily tip (36 tips) + a 5-point daily checklist that resets each day
- **🎯 Targets** – LDL, HDL, triglycerides, total cholesterol, fasting glucose and HbA1c bands (Singapore MOH / SGH reference ranges), plus key ratios (non-HDL, TC/HDL, TG/HDL) and advanced tests to ask about (ApoB, Lp(a), CAC, HOMA-IR)
- **🧮 My Numbers** – enter results in mmol/L or mg/dL, get instant banding, ratios and a personalised focus list; log results over time and see the change
- **🃏 Info Cards** – tap-to-flip info pack on LDL, HDL, TG, total cholesterol, sugar and fats
- **🧭 Angles** – 15 levers (diet, exercise, weight, sleep, stress, coffee, gut, time-restricted eating…) filterable by which number they move, with evidence strength
- **🚀 Innovative** – 14 smart ideas (12-week lab sprint, CGM spike hunt, glucose-sink walks, exercise snacks, food order hack, 50/50 rice…) and an honest supplement guide
- **🛒 FairPrice List** – tickable NTUC FairPrice shopping list (sterol milks, oats, psyllium, soy, nuts, oily fish, oils, produce, drinks) plus what to leave on the shelf
- **🍜 Hawker Swaps** – Singapore kopitiam/hawker swaps and the My Healthy Plate rule
- **📅 12-Week Plan** – one habit per week with progress tracking

All data stays in the browser (localStorage). No backend, no tracking.

## Deploy
The app is `public/index.html`, served as Cloudflare Workers static assets (`wrangler.jsonc`).

Cloudflare dashboard → Workers & Pages → Create → Import a repository → `CholesApp` → Deploy (no build command needed). Every push to `main` redeploys automatically.

Custom domain: Worker `cholesapp` → Settings → Domains & Routes → Add → Custom domain → `choles.listedin.org`.

## Disclaimer
Educational information only, not medical advice. See a doctor if LDL ≥ 4.9 mmol/L, fasting glucose ≥ 7.0 mmol/L, TG ≥ 4.5 mmol/L, or you have heart disease, diabetes or a strong family history.

CholesApp v1.1.0 · 2026 · built by MohdR
