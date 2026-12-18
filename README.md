# EuropaTaxi24 (europetaxi24.be)

Dört dilli (fr / nl / en / tr) rezervasyon sitesi: sabit fiyat, Mollie ile online kapora ya da tam ödeme, Netlify Functions.

- `kaynak/` — site kaynağı (şablon, metinler, fiyat verisi, ödeme kodu, testler)
- `netlify-out/` — Netlify'ın yayınladığı hazır paket (`public/` + `netlify/functions/`)
- `netlify.toml` — Netlify ayarı (publish: `netlify-out/public`)

## Güncelleme
    python3 kaynak/build.py
    python3 kaynak/vercel_build.py --test-ucu-yok
    python3 kaynak/netlify_build.py      # netlify-out/ yeniden üretilir
Sonra `main` dalına commit + push; Netlify kendisi yayınlar.

## Ortam değişkenleri (Netlify; kodda ASLA yok)
SITE_URL, MOLLIE_API_KEY, SIGNING_SECRET, SMTP_HOST, SMTP_USER, SMTP_PASS, MAIL_FROM, COMPANY_EMAIL, GOOGLE_SERVER_KEY, ADMIN_PASSWORD
