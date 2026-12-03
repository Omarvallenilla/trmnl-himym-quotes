# ☂️ TRMNL — How I Met Your Mother Quotes Plugin

A custom [TRMNL](https://usetrmnl.com/) Private Plugin inspired by *The Office* TRMNL plugin, displaying quotes and character portraits from **How I Met Your Mother** across both **TRMNL OG** and **TRMNL X**.

---

## ✨ Features

- **Zero Backend Required:** Uses TRMNL's **Polling** strategy against a static JSON file (`data/himym_quotes.json`) with a prime-mixed Liquid timestamp hash (avoiding even-modulo cycling on fixed refresh intervals) and a built-in fallback.
- **E-Ink Optimized Portraits:** Uses TRMNL's `image-dither` class and `grayscale(100%) contrast(125%)` styling, with responsive sizing for both **TRMNL OG** (800×480) and **TRMNL X**.
- **All 4 TRMNL Layouts Supported:**
  - `full.liquid` — Hero layout with responsive portrait, quote (`data-clamp="5"`), character name, and episode metadata.
  - `half_horizontal.liquid` — Compact horizontal split with 90×110 thumbnail and `data-clamp="3"`.
  - `half_vertical.liquid` — Centered vertical stack with 110×130 portrait and `data-clamp="5"`.
  - `quadrant.liquid` — Compact card with 38×38 avatar and `data-clamp="4"`.
- **60 Curated Quotes:** Real show quotes spanning Barney Stinson, Ted Mosby, Marshall Eriksen, Lily Aldrin, Robin Scherbatsky, and Tracy McConnell.

---

## 📁 Repository Structure

```text
trmnl-himym-quotes/
├── data/
│   └── himym_quotes.json         # Quotes & character image URL dataset
├── deploy/
│   └── .htaccess.example         # Hardened Apache/LiteSpeed config for static hosting
├── images/
│   └── .gitkeep                  # Place character portraits here (barney.png, ted.png, etc.)
├── src/
│   ├── shared.liquid             # Prime-mixed Liquid selection logic and responsive CSS
│   ├── full.liquid               # Full screen layout
│   ├── half_horizontal.liquid    # Half Horizontal layout
│   ├── half_vertical.liquid      # Half Vertical layout
│   └── quadrant.liquid           # Quadrant layout
├── LICENSE
├── README.md
└── settings.yml                  # TRMNL Private Plugin / Recipe manifest
```

---

## 🚀 Setup Guide

### 1. Prepare Character Portraits
Add 6 high-contrast portrait PNGs (recommended ~300×400 px or 400×533 px, head-and-shoulders framing) to `images/`:
- `barney.png`
- `ted.png`
- `marshall.png`
- `lily.png`
- `robin.png`
- `tracy.png`

### 2. Host `himym_quotes.json` and `images/`
Upload `data/himym_quotes.json` and `images/` to your HTTPS static host (e.g., `https://trmnl.example.com/himym_quotes.json` and `https://trmnl.example.com/images/...`), and update the `"image"` URLs inside `himym_quotes.json` to match your domain.

### 3. Create the Private Plugin in TRMNL
1. Go to **Plugins → Private Plugins → Create New** in your TRMNL dashboard.
2. Set **Name** to `HIMYM Quotes`.
3. Configure **Polling**:
   - **Strategy:** `Polling`
   - **Polling URL(s):** `https://trmnl.example.com/himym_quotes.json` *(Note: do **not** add `/images/` to Polling URL(s)—TRMNL fetches images directly via the `<img>` tag in Liquid).*
   - **Polling Verb:** `GET`
   - **Nearest refresh rate:** `1 hour` or `1 day`
4. Click **Save** to open the Markup Editor.

### 4. Add the Liquid Templates
Copy the contents of each file in `src/` into the corresponding tab in the TRMNL Markup Editor:
- `src/shared.liquid` → **Shared** tab
- `src/full.liquid` → **Full** tab
- `src/half_horizontal.liquid` → **Half Horizontal** tab
- `src/half_vertical.liquid` → **Half Vertical** tab
- `src/quadrant.liquid` → **Quadrant** tab

Click **Force Refresh** and check **{ } Variables** to confirm `quotes` and `image` URLs resolve cleanly.

---

## 🔒 Optional: Hardening Static Hosting (`.htaccess`)

If you host `himym_quotes.json` and `images/` on an Apache or LiteSpeed shared host (such as Hostinger), `deploy/.htaccess.example` provides a hardened baseline:
- Disables directory browsing (`Options -Indexes`).
- Enforces access strictly through your dedicated subdomain.
- Explicitly allows static image files (`png`, `jpg`, `jpeg`, `webp`, `svg`) while blocking PHP/CGI/script execution.
- Restricts `.json` polling to TRMNL's published server IPs (`https://trmnl.com/api/ips`) plus your own IP for browser previews.
- Sets `Cache-Control: no-store` on `.json` responses and 24-hour caching on images.

---

## 💡 Get TRMNL

Thinking about getting a TRMNL e-ink device? Feel free to use my [TRMNL referral link](https://trmnl.com/?ref=OmarVallenilla) (disclosure: it's a Give $10, Get $10 referral—you get $10 off and I get $10 too).

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
