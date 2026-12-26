# PRISMA Sistem Informasi

Aplikasi web untuk konsultan teknik konstruksi dalam memantau proyek, dari
perencanaan anggaran dan jadwal hingga laporan harian di lapangan.

## Fitur Utama
- **Laporan harian:** cuaca, personil, peralatan, uraian pekerjaan, foto, dan dokumen
- **Alur verifikasi:** laporan dapat disetujui atau ditolak
- **RAB dan Kurva S:** pemantauan progres proyek
- **GIS:** data dan dokumen proyek berbasis lokasi
- **Ekspor:** PDF dan Excel, termasuk unduhan banyak laporan sekaligus
- **Impor Excel:** dilengkapi template per proyek
- **Antarmuka:** responsif di ponsel dan mendukung mode gelap

## Kelebihan
- Menyatukan data proyek dan pelaporan lapangan dalam satu aplikasi
- Format laporan disesuaikan dengan kebutuhan pengawasan konstruksi
- Tampilan menyesuaikan peran pengguna

## Tantangan Teknis
- Menghubungkan uraian pekerjaan harian dengan item RAB untuk menghitung progres
- Mengelola jadwal proyek, termasuk perubahan (addendum)
- Menyusun dokumen cetak PDF dan Excel dari data yang panjangnya bervariasi
- Membaca kembali file Excel menjadi data laporan dan mencegah duplikasi

## Teknologi
Laravel (Sanctum, DomPDF, Laravel Excel) · React · Vite · Tailwind CSS
