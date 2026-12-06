# Fir Fam Budget — halaman OAuth (home / privacy / terms)

Tiga halaman statis untuk mengisi **OAuth consent screen → Branding / App domain** di Google Cloud
Console. Tanpa JavaScript, tanpa dependensi, cukup file statis.

```
index.html    -> Application home page
privacy.html  -> Privacy policy
terms.html    -> Terms of service
style.css     -> dipakai ketiganya
```

## Sebelum deploy: ganti placeholder

Ada string `CONTACT_EMAIL` di `index.html`, `privacy.html`, `terms.html`.
Ganti dengan email developer (idealnya sama dengan "User support email" di consent screen):

```bash
sed -i 's/CONTACT_EMAIL/kamu@gmail.com/g' index.html privacy.html terms.html
```

## Deploy (pilih satu, semuanya gratis)

### A. GitHub Pages
```bash
gh auth login                       # sekali saja, token di mesin ini sudah kedaluwarsa
gh repo create fir-fam-budget-site --public --source=. --push
gh api -X POST repos/:owner/fir-fam-budget-site/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
# hasil: https://<username>.github.io/fir-fam-budget-site/
```

### B. Netlify Drop
Buka https://app.netlify.com/drop lalu drag folder `site/` ini. Dapat URL `<nama>.netlify.app`.

### C. Cloudflare Pages
Dashboard → Workers & Pages → Create → Pages → Upload assets → drag folder ini.

### D. Domain sendiri
Upload ketiga file ke `public_html` atau jalankan reverse proxy ke folder ini.

## Isi field di Google Cloud Console

| Field | Nilai |
|---|---|
| Application home page | `https://<domain>/` |
| Privacy policy URL | `https://<domain>/privacy.html` |
| Terms of service URL | `https://<domain>/terms.html` |
| Authorized domains | `<domain>` — tanpa `https://`, tanpa path |

`<domain>` contohnya `username.github.io`, `firfam.netlify.app`, atau `firfambudget.com`.

## Catatan penting

- **Authorized domain harus bisa diverifikasi.** Tambahkan domain itu sebagai property di
  https://search.google.com/search-console (verifikasi lewat file HTML atau meta tag — untuk
  `*.github.io` / `*.netlify.app` cara ini biasanya diterima). Kalau Google menolak subdomain
  gratis, pakai domain sendiri.
- **Tailscale tidak bisa dipakai** di sini: `100.x.x.x` dan `*.ts.net` bukan domain yang bisa
  diverifikasi Google, jadi tidak akan lolos sebagai authorized domain.
- **Field ini opsional untuk app pribadi.** Google baru mewajibkan home page + privacy + terms +
  authorized domain saat mengajukan *verification* (app dipakai publik). Untuk pemakaian sendiri
  dengan app unverified (≤100 user), consent screen tetap bisa disimpan dan dipublish tanpa field ini.
- Isi privacy policy harus tetap sinkron dengan scope yang benar-benar diminta: sekarang
  `spreadsheets` dan `drive.file`. Kalau nanti menambah scope (mis. `drive` penuh atau Gmail),
  halaman ini wajib diperbarui.
