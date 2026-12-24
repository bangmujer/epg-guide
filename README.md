# EPG Indonesia

<p align="center">
  <img src="logo.svg" width="128" alt="EPG Indonesia logo">
</p>

<p align="center">
  <strong>Jadwal acara TV Indonesia format XMLTV, diambil otomatis dari Vidio, Vision+, RCTI+, CubMu, MAXstream, dan Dens.TV.</strong>
</p>

<p align="center">
  <a href="#cara-pakai"><img src="https://img.shields.io/badge/format-XMLTV-blue" alt="Format XMLTV"></a>
  <a href="#sumber"><img src="https://img.shields.io/badge/sumber-6_layanan-green" alt="6 sumber"></a>
  <a href="#fitur-utama"><img src="https://img.shields.io/badge/channel-200%2B-orange" alt="200+ channel"></a>
  <a href="#jadwal-update"><img src="https://img.shields.io/badge/update-2x_sehari-brightgreen" alt="Update 2x sehari"></a>
  <a href="#fitur-utama"><img src="https://img.shields.io/badge/logo-otomatis-purple" alt="Logo otomatis"></a>
  <a href="#cara-pakai"><img src="https://img.shields.io/badge/zona_waktu-Asia%2FJakarta_(WIB)-red" alt="Zona waktu Asia/Jakarta"></a>
</p>

EPG Indonesia adalah guide jadwal acara (Electronic Program Guide) format
XMLTV untuk channel TV Indonesia dan internasional yang tayang di layanan
streaming Indonesia. Jadwalnya diambil otomatis dari API publik tiap
layanan, digabung jadi satu guide, dan diperbarui **2x sehari**
(00:30 & 12:30 WIB) oleh GitHub Actions — tanpa akun, tanpa server
sendiri, tinggal tempel link-nya ke pemutar IPTV.

Semua jam dalam zona **Asia/Jakarta (WIB, +0700)**. Repo ini hanya berisi
metadata jadwal (judul acara, jam tayang, sinopsis, logo channel);
tidak ada stream, playlist, atau konten video.

## Fitur Utama

### Guide Gabungan

- Satu file `guide.xml` (+ versi gzip `guide.xml.gz`) berisi ratusan
  channel dari semua sumber, horizon sampai 3 hari ke depan
- Channel yang sama dari beberapa sumber tidak dobel: yang dipakai
  jadwal dengan skor kualitas tertinggi (total durasi acara asli),
  jadi jadwal pengisi 5-menitan berjudul nama channel tidak mengalahkan
  jadwal beneran dari sumber lain
- `tvg-id` yang rapi dan konsisten antar sumber, misalnya `RCTI.id`,
  `SCTV.id`, `MetroTV.id`, `Trans7.id`, `iNews.id` — ejaan beda antar
  layanan ("Inews" vs "iNews", "TRANS TV" vs "Trans TV") disamakan
- Judul, sinopsis, kategori, dan ikon acara ikut dibawa kalau sumbernya
  menyediakan
- **Logo channel otomatis** (`tvg-logo`): tiap channel membawa
  `<icon src="...">` dari layanan asalnya (Vidio, Vision+, RCTI+,
  CubMu, MAXstream, Dens.TV), dan kalau sumber pemenang jadwalnya tidak
  bawa logo, logonya dipinjam dari sumber lain untuk channel yang sama.
  Pemutar yang membaca ikon EPG langsung menampilkannya; buat playlist
  sendiri, URL logo tiap channel juga ada di `channels.json`

### Guide Per Sumber

- File terpisah per layanan di folder `guides/` kalau playlist kamu
  lebih cocok dengan salah satu layanan: `vidio.xml`, `visionplus.xml`,
  `rctiplus.xml`, `cubmu.xml`, `maxstream.xml`, `dens.xml`
- `channels.json` — daftar channel di guide gabungan beserta `tvg-id`,
  URL logo (`tvg-logo`), sumber pemenang, dan jumlah acaranya
- `status.json` — laporan run terakhir: channel, jumlah acara, horizon,
  dan error per sumber

### Otomatisasi

- GitHub Actions menjalankan grabber tiap 00:30 & 12:30 WIB, plus bisa
  dijalankan manual dari tab Actions (input `days` untuk horizon)
- Satu sumber gagal/down tidak menggagalkan guide: sumber lain tetap
  diterbitkan dan kegagalannya tercatat di `status.json`
- Kalau total acara anjlok di bawah ambang aman, `guide.xml` lama
  **tidak ditimpa** guide rusak
- Grabber hanya memakai standard library Python — tidak ada dependensi
  yang perlu diinstall

## Sumber

| Sumber | Cara ambil | Horizon |
|---|---|---|
| [Vidio](https://www.vidio.com/schedule/tv) | API jadwal livestreaming (kunci tamu publik web) | 3 hari |
| [Vision+](https://www.visionplus.id/channel) | API jadwal channel | 3 hari |
| [RCTI+](https://www.rctiplus.com) | Jadwal tertanam di halaman Live TV (RCTI, MNCTV, GTV, iNews) | hari ini* |
| [CubMu](https://www.cubmu.com/live-tv) | API EPG Transvision, token tamu otomatis seperti webnya | 3 hari† |
| [MAXstream](https://maxstream.tv) | API jadwal channel | hari ini* |
| [Dens.TV](https://www.dens.tv) | API EPG per tanggal | 3 hari |
| [MNC Vision](https://www.mncvision.id/schedule) | Tabel jadwal publik | hari ini, opsional‡ |

\* Web/API-nya memang hanya menyediakan jadwal sampai hari ini; untuk
channel yang sama, jadwal hari berikutnya di guide gabungan diambil dari
sumber lain yang horizonnya lebih panjang (mis. RCTI dari Vision+,
SCTV dari Vidio).

† CubMu bisa diakses tanpa login: webnya otomatis memasukkan
pengunjung sebagai guest, dan grabber ini mengikuti alur yang sama.
Tapi WAF BytePlus di depan cubmu.com memblokir banyak IP datacenter
(termasuk sebagian runner GitHub Actions) dengan 403 sebelum halaman
termuat, jadi dari Actions CubMu bisa saja kosong — cek `status.json`.
Dari IP residential alur tamunya jalan.

‡ Modul MNC Vision tidak ikut run otomatis: servernya men-throttle
request per-channel, dan channel MNC umumnya sudah ter-cover Vision+.

## Cara Pakai

Link guide gabungan, langsung tempel ke pemutar IPTV
(TiviMate, OTT Navigator, Kodi, VLC, Televizo, dan sejenisnya):

```
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guide.xml
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guide.xml.gz
```

Guide per sumber:

```
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guides/vidio.xml
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guides/visionplus.xml
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guides/rctiplus.xml
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guides/cubmu.xml
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guides/maxstream.xml
https://raw.githubusercontent.com/bangmujer/epg-guide/main/guides/dens.xml
```

Di playlist M3U, `tvg-id` tiap channel harus sama dengan id channel di
EPG ini (daftar lengkapnya di [`channels.json`](channels.json)):

```m3u
#EXTM3U x-tvg-url="https://raw.githubusercontent.com/bangmujer/epg-guide/main/guide.xml"
#EXTINF:-1 tvg-id="RCTI.id" tvg-name="RCTI" tvg-logo="https://static.rctiplus.id/media/400/files/fta_rcti/Channel_Logo/RCTI.png",RCTI
http://contoh-stream-kamu/rcti.m3u8
```

## Pemutar yang Cocok

Guide ini XMLTV standar, jadi jalan di pemutar IPTV yang mendukung
EPG eksternal, misalnya:

- **TiviMate** — tempel link `guide.xml` di pengaturan EPG, logo channel
  ikut tampil dari ikon EPG / `tvg-logo` playlist
- **OTT Navigator** — tambahkan sebagai sumber EPG XMLTV
- **Kodi** (PVR IPTV Simple Client) — isi kolom XMLTV URL
- **VLC, Televizo, dan pemutar sejenis** — selama mendukung `x-tvg-url`
  di playlist M3U atau URL EPG terpisah

## Jadwal Update

| Waktu (WIB) | Isi |
|---|---|
| 00:30 | Guide 3 hari ke depan dari semua sumber |
| 12:30 | Guide 3 hari ke depan dari semua sumber, jadwal hari ini diperbarui |

Hasil tiap run bisa dicek di [`status.json`](status.json): waktu
pengambilan, jumlah channel/acara per sumber, dan horizon guide-nya.

## Keterbatasan

- RCTI+ dan MAXstream hanya menyediakan jadwal sampai hari ini dari
  web/API publiknya; horizon lebih panjang untuk channel yang sama
  datang dari sumber lain di guide gabungan
- CubMu bergantung pada lolos-tidaknya IP pengambil dari WAF BytePlus;
  dari IP datacenter sering kena 403 (lihat catatan † di atas)
- Jadwal adalah milik tiap layanan dan bisa berubah sewaktu-waktu;
  EPG ini mengikuti apa yang API mereka kirim saat run terakhir
  (cek `generated_at` dan `horizon_until` di `status.json`)
- Tidak ada stream atau playlist di repo ini — EPG saja, playlist-nya
  bawa sendiri

## Dokumentasi

- [`status.json`](status.json) — status pengambilan terakhir per sumber
- [`channels.json`](channels.json) — daftar channel + `tvg-id` guide gabungan
- Guide diperbarui otomatis 2x sehari (00:30 & 12:30 WIB) dari repo
  source terpisah yang tidak dipublikasikan; repo ini hanya berisi
  hasil EPG-nya

## Kredit

Nama layanan, channel, logo, dan jadwal adalah milik pemiliknya
masing-masing (Vidio/Emtek, Vision+ & RCTI+/MNC, CubMu/Transvision,
MAXstream/Telkomsel, Dens.TV, MNC Vision). Repo ini tidak berafiliasi
dengan mereka; EPG ini untuk penggunaan pribadi.

Dibuat oleh [bangmujer](https://github.com/bangmujer).
