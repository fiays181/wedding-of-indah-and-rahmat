# Undangan Digital Rahmat & Indah

Website statis responsif untuk Cloudflare Pages.

## Isi
- `index.html` — website undangan interaktif.
- `assets/` — sampul, ilustrasi pasangan, serta potongan ilustrasi mempelai.

## Fitur
- Tampilan responsif untuk HP, tablet, dan desktop.
- Nama tamu melalui parameter URL `?to=Nama%20Tamu`.
- Hitung mundur menuju akad nikah.
- Navigasi bagian, detail akad/resepsi, tautan Google Maps.
- Form RSVP yang menyiapkan pesan WhatsApp.
- Metadata dasar untuk pratinjau tautan.

## Deploy gratis ke Cloudflare Pages
1. Buka https://dash.cloudflare.com/ lalu masuk/daftar.
2. Pilih **Workers & Pages** → **Create application** → **Pages** → **Upload assets**.
3. Unggah folder hasil ekstrak `rahmat-indah-undangan` (isi folder harus menampilkan `index.html` dan folder `assets`).
4. Beri nama proyek, misalnya `undangan-rahmat-indah`, lalu pilih **Deploy**.
5. Cloudflare akan memberikan alamat `*.pages.dev`. Buka alamat itu dari HP untuk menguji sebelum dibagikan.

## Personalisasi nama tamu
Tambahkan `?to=Nama%20Tamu` pada akhir alamat. Contoh:
`https://NAMA-PROYEK.pages.dev/?to=Bapak%20Budi`

## Catatan penting sebelum dibagikan
- RSVP diarahkan ke WhatsApp 6282241227648 (sama dengan nomor DANA pada referensi undangan).
- Musik latar instrumental original yang ringan sudah disertakan; tekan tombol Musik untuk memutar atau menjeda. Browser tidak mengizinkan autoplay sebelum interaksi pengguna.
- Tautan Maps memakai alamat yang diberikan: Pondok RT 02/04, Gaum, Tasikmadu, Karanganyar. Hasil pencarian Maps tetap perlu dicek karena belum ada koordinat/pin lokasi yang dikonfirmasi.
- Mohon periksa kembali ejaan nama orang tua dan alamat. Isi saat ini mengikuti data yang telah tersedia pada percakapan.
