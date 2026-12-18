<div align="center">
  <img src="assets/banner.svg" alt="ShadowGrid" width="100%">
</div>

# ShadowGrid

Platform audit keamanan web oleh ShadowForce. Satu pemindaian menghasilkan satu laporan yang bisa dipakai mengambil keputusan: temuan, bukti, tingkat risiko, dan urutan perbaikan.

- Status: tersedia untuk operator terverifikasi
- Alamat: https://shadowgrid.shadowforce.id
- Dokumentasi penggunaan: https://shadowforce.id/#dokumentasi

> Repositori ini memuat dokumentasi produk. Kode platform tidak dipublikasikan.

## Ringkasan

ShadowGrid memeriksa postur keamanan sebuah domain dan aplikasi web dari luar. Pemindaian berjalan sebagai pekerjaan terpisah, dibatasi pada HTTP dan HTTPS, dan menolak target internal sejak resolusi DNS. Hasilnya disusun sebagai laporan, bukan daftar peringatan mentah.

## Cakupan pemeriksaan

| Kelompok | Modul | Yang diperiksa |
| --- | --- | --- |
| Transport dan DNS | DNS records, mail security, TLS | A, AAAA, MX, NS, TXT, SPF, DMARC, CAA; rantai sertifikat, protokol, cipher |
| Header dan kebijakan | HTTP headers, CORS | HSTS, CSP, nosniff, frame protection, referrer policy, konfigurasi lintas-origin |
| Permukaan jaringan | Port exposure, NMAP TCP, NMAP UDP | Port terbuka dan layanan yang merespons |
| Aplikasi web | XSS, SQL injection, directory bruteforce, admin finder | Titik masuk umum dan panel administratif |
| Kerentanan | CVE check, Nuclei, Nessus, OpenVAS, OWASP ZAP (pasif dan aktif) | Validasi temuan sesuai cakupan yang disetujui |
| Aset dan kebocoran | Subdomain enumeration, CMS fingerprint, JS bundle audit, GitHub leak intelligence, ParamSpider | Aset yang tidak terdokumentasi, isi bundle, kebocoran repositori, URL historis |

Total 22 modul aktif. Modul aktif seperti Nuclei, ZAP, dan NMAP hanya dijalankan pada cakupan yang disetujui.

## Laporan

Laporan PDF disusun untuk dua pembaca: pengambil keputusan dan tim teknis.

- Ringkasan eksekutif dan kartu indikator
- Lingkup dan metodologi
- Postur risiko dengan kontributor terbobot
- Matriks pertahanan berlapis: jaringan, web, DNS, aplikasi
- Temuan per modul dengan bukti dan pemetaan MITRE ATT&CK
- Peta eksposur aset dan analisis rantai serangan
- Peta jalan remediasi dengan SLA
- Rekomendasi defensif, keamanan transport, dan lampiran

## Cara kerja

1. **Masuk.** Autentikasi memakai akun Google; akun baru dibuat otomatis pada login pertama.
2. **Tentukan target.** Hanya domain yang Anda miliki atau yang izin tertulisnya Anda pegang.
3. **Pilih modul.** Mode pasif aman untuk produksi; modul aktif mengikuti cakupan yang disetujui.
4. **Baca laporan.** Temuan, bukti, dan urutan perbaikan; laporan dapat diunduh sebagai PDF.

## Arsitektur

- Node.js dan Express dengan template EJS, Tailwind CSS untuk antarmuka
- Autentikasi Google melalui Firebase; sesi disimpan di berkas dengan proteksi CSRF
- Pemindaian berjalan sebagai pekerjaan asinkron dengan pembatasan laju
- Generator laporan PDF ditulis sendiri, tanpa ketergantungan layanan luar
- Guard SSRF: hanya HTTP/HTTPS pada port default, target privat dan internal ditolak, redirect divalidasi ulang

## Batas yang dijaga

- Target privat, localhost, link-local, dan hostname internal ditolak sejak resolusi DNS dan diperiksa ulang saat koneksi.
- Cookie disensor sebelum metadata disimpan.
- Setiap pemindaian tercatat atas nama akun operator.
- Pemakaian hanya untuk aset yang Anda miliki atau kuasai.

## Akses

Akses diberikan per operator setelah verifikasi. Kredit pemindaian ditambahkan admin; tidak ada pembelian otomatis dan tidak ada harga yang dicantumkan di repositori ini.

Ajukan akses melalui [shadowforce.id](https://shadowforce.id/#kontak) atau [support@shadowforce.id](mailto:support@shadowforce.id).

## Lisensi

Dokumentasi ini milik ShadowForce. Kode platform tidak dipublikasikan dan tidak dilisensikan untuk redistribusi.
