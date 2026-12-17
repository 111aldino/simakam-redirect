# SIMAKAM Redirect

Redirect domain **simakam.loc.cc** ke website SIMAKAM yang live di
https://aldino.alwaysdata.net

## Kenapa repo ini ada

SIMAKAM (Sistem Informasi Manajemen Pemakaman, proyek UAS Laravel TPU)
di-hosting di AlwaysData plan Free. Plan Free AlwaysData tidak bisa
memakai custom domain, jadi domain simakam.loc.cc (diklaim di Yunamo)
tidak bisa ditempel langsung ke hostingnya.

Solusinya: repo ini di-hosting di GitHub Pages dengan custom domain
simakam.loc.cc, dan isinya hanya halaman redirect. Pengunjung yang
membuka simakam.loc.cc otomatis dialihkan ke aldino.alwaysdata.net
(alamat di browser berubah, bukan iframe/wrapping).

## Isi

- `index.html` — halaman redirect (meta refresh + JavaScript,
  path/query/hash diteruskan).
- `CNAME` — custom domain GitHub Pages: simakam.loc.cc.

## Cara jalanin

Tidak ada yang perlu dijalankan. Push ke branch `main`, GitHub Pages
men-deploy otomatis. DNS simakam.loc.cc mengarah ke GitHub Pages
(A records 185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153).
