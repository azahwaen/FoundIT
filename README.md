# FoundIT
Aplikasi rekomendasi rute terpendek berbasis Java Swing yang membantu pengguna menentukan rute perjalanan terbaik antara dua lokasi dengan membandingkan beberapa alternatif jalur. Project ini dibuat untuk memenuhi UAS Mata Kuliah Aljabar Linear dengan konsep ruang vektor dan norm vektor sebagai dasar perhitungan jarak.

## Fitur
- **Add Places** untuk menyimpan lokasi beserta koordinat (X, Y) dan keterangan, lalu menampilkannya dalam tabel.
- **Route Founder** untuk memilih lokasi awal dan tujuan, lalu membandingkan jarak dan tingkat kepadatan dari beberapa jalur.
- **Rekomendasi rute** untuk menentukan jalur dengan skor terkecil, yaitu jarak dikali faktor tingkat kepadatan jalan.

## Teknologi yang Digunakan
- Java
- Java Swing
- Apache NetBeans IDE

## Cara Menjalankan
1. Clone repository:
   ```bash
   git clone [link repository github ini]
   ```
2. Buka folder project di **Apache NetBeans**.
3. Klik kanan project → **Clean and Build**.
4. Klik **Run File**.

## Cara Penggunaan
1. Buka menu **Add Places**, lalu masukkan nama tempat, koordinat X dan Y, dan keterangan. Klik **Save**. Simpan minimal dua lokasi.
2. Klik **Route Founder**, lalu pilih lokasi awal, lokasi tujuan, dan dua jalur alternatif.
3. Klik **Search** untuk melihat jarak, skor, dan rekomendasi rute.

## Struktur File
| File | Fungsi |
|---|---|
| `AddCoordinatFrame.java` | Form input lokasi dan penyimpanan data lokasi |
| `CariRuteFrame.java` | Form pencarian rute, perhitungan jarak, dan rekomendasi |
| `Lokasi.java` | Kelas data untuk satu lokasi (nama, koordinat, keterangan) |
| `Rute.java` | Kelas data rute alternatif beserta tingkat kepadatannya |

## Konsep Aljabar Linear
- **Titik sebagai vektor** = setiap lokasi dianggap vektor di R² dengan komponen (x, y).
- **Vektor ruas jalan** = selisih dua titik berurutan, `v = B − A`.
- **Norm vektor** = panjang ruas dihitung dengan `‖v‖ = √(v · v) = √(x² + y²)`.
- **Hasil kali dalam atau dot product** = `v · v = x² + y²` dipakai untuk menghitung norm.
- **Jarak total jalur** = jumlah norm seluruh ruas dari awal sampai tujuan.
- **Skalar** = skor dihitung sebagai `jarak × faktor kepadatan`.

## Dibuat oleh
Nama : Azahwa Ezarmei Narita
NPM : 140810250044
Kelas : C
