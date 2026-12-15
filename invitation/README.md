# 💍 Digital Khmer Wedding Invitation

**លី សំណាង & ឡុង ចាន់ចន្ទ** · 18 · 01 · 2027

A single-page, mobile-first digital wedding invitation (HTML + CSS + JS in one file).
Upload the whole **`invitation`** folder to any static host — nothing else is needed.

---

## 📁 Files

```
invitation/
├─ index.html          ← the whole site (HTML + CSS + JS)
├─ README.md
└─ assets/
   ├─ cover.jpg        ← FrontPage.jpeg   (ទំព័រទី១ / cover with the wax seal)
   ├─ letter.jpg       ← Second Page.jpeg (លិខិតអញ្ជើញ)
   ├─ names.jpg        ← fullnamedesign.jpeg (ឈ្មោះគូស្នេហ៍)
   ├─ photo1.jpg       ← 1.png            (hero + gallery)
   ├─ photo2.jpg       ← 2.jpeg           (gallery)
   ├─ photo3.jpg       ← 3.jpeg           (gallery)
   └─ music.mp3        ← (ដាក់ឯកសារចំរៀងនៅទីនេះ — not included yet)
```

> The original full-resolution images are still in the parent folder
> (`LySamNang Weeding/`). The files in `assets/` are compressed copies for fast loading.

---

## 🚀 How to host

**Easiest — Netlify Drop**
1. Go to <https://app.netlify.com/drop>
2. Drag the **`invitation`** folder into the page.
3. Done — you get a link like `https://xxxx.netlify.app`.

**GitHub Pages / Cloudflare Pages / Vercel / any web hosting**
Upload the contents of the `invitation` folder so that `index.html` sits at the site root.

Works on any static host — no build step, no backend.

---

## 🎵 Add background music (optional)

1. Put your song at `assets/music.mp3`.
2. The visitor clicks the wax seal → the song starts automatically (browser allows it because it's a click).
3. A small vinyl button (bottom-right) + the “បើកចំរៀង” disc lets them pause/play.

> If the file is missing the page still works — it just shows a small hint asking for `assets/music.mp3`.

---

## ✏️ Things to edit

Search in `index.html` for `EDIT` / `✏️` — all editable spots are marked. Quick map:

| What | Where |
|---|---|
| Countdown date & time | script → `var TARGET = new Date('2027-01-18T17:00:00+07:00').getTime();` |
| Venue name / address | section `#venue` → `<h3 class="venue-name">` + `.venue-addr` |
| Google Maps link | section `#venue` → `<a class="btn-gold" href="...">` |
| Google Maps embed | section `#venue` → `<iframe src="https://maps.google.com/maps?q=...">` |
| Schedule (កម្មវិធី) | section `#program` → `.timeline` items (placeholders right now) |
| Couple names / date texts | hero `#welcome`, `#couple`, footer, `<title>` |
| Cover click position | CSS `.seal-btn { top: 72.8%; width: 21% }` — only if you replace `cover.jpg` |
| Pedals / sparkles / butterflies | CSS section 12 (`.bfly`, `.flower`, `.petal`) — add more by duplicating `<span class="bfly" style="--x:..;--y:..;--s:..;--bc:#color">…` |
| Default wishes | script → `DEFAULT_WISHES` |

> ⚠️ The venue card, map and schedule currently hold neutral placeholder info
> (`ខេត្តព្រះវិហារ` + sample program) — update them with the real address/times before sharing.

---

## ✨ Features

- **Page 1 → Page 2**: full-screen cover with the original «បើកធៀប» wax seal (clickable, pulsing glow) → fades into the invitation.
- **Animations**: flying butterflies (flapping wings), falling flower petals, twinkling sparkles, swaying lanterns, live countdown, scroll-reveal, gold shimmer titles.
- **Sections**: Welcome/Hero → Invitation letter (tap to zoom) → Countdown → Photo gallery (tap to zoom) → Names design → Program timeline → Venue + Google Map → Wishes (saved in the visitor's browser) → Footer.
- **Music toggle** (vinyl disc) + **lightbox** (Esc / tap to close).
- **Responsive** (phone-first, looks good on desktop too), `prefers-reduced-motion` friendly, keyboard accessible.
- Khmer fonts: **Moul** (titles) + **Kantumruy Pro** (body) via Google Fonts.

---

## 📝 Notes

- Wishes are stored in the visitor's own browser (`localStorage`) — they are not sent to a server.
  If you want real shared wishes, connect a form backend / Google Sheet later.
- Total page weight ≈ **2.4 MB** (images already compressed).
- Tested at 390×844 (mobile) and 1280×800 (desktop) in Chromium.
