# Dashboard Pelaporan Kerangka EXCEL@UPM

Dashboard pelaporan pelaksanaan Kerangka EXCEL@UPM oleh Fakulti, Sekolah dan Pusat.
Diselaraskan oleh Seksyen Pembangunan Pengajaran dan Pembelajaran (PPP),
Pusat Pembangunan dan Kecemerlangan Kepimpinan Akademik (CADe-Lead), Universiti Putra Malaysia.

## Kandungan

| Fail / folder | Fungsi |
|---|---|
| `index.html` | Halaman dashboard (Log Masuk, Super Admin, Pentadbir PTJ, Ringkasan Umum) |
| `assets/` | Logo Jata Negara, logo UPM dan gambar latar Anjung Putra |
| `lib/` | Pustaka untuk eksport Excel (`xlsx.mini.min.js`) dan Word (`docx.umd.js`) |
| `.nojekyll` | Memastikan GitHub Pages menyiarkan fail seperti sedia ada |
| `robots.txt` | Meminta enjin carian tidak mengindeks laman ini |

## Penerbitan (GitHub Pages)

1. Muat naik semua fail dan folder ini ke akar (root) repositori.
2. Settings → Pages → Source: *Deploy from a branch* → Branch: `main` → Folder: `/ (root)` → Save.
3. Laman akan tersedia di `https://<nama-akaun>.github.io/<nama-repositori>/` dalam beberapa minit.

## Kemas kini akaun pengguna

Akaun Super Admin dan Pentadbir PTJ diurus dalam Google Sheet CADe-Lead.
Selepas Sheet dikemas kini, `index.html` perlu dijana semula dan dimuat naik semula ke repositori ini.
Kata laluan disimpan dalam bentuk cincangan (SHA-256) sahaja — jangan muat naik fail yang mengandungi kata laluan teks biasa.

## Penafian

Dashboard ini hanya menggunakan alamat e-mel rasmi UPM yang dikemukakan oleh PTJ sebagai ID pengguna.
Kata laluan dashboard ditetapkan oleh Super Admin (Seksyen PPP, CADe-Lead) dan bukan kata laluan e-mel UPM.
