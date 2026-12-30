# Panduan Preview Komponen Framer

Gunakan panduan ini untuk membuat halaman dokumentasi dengan pola visual **Contact Dock**. Pengunjung bisa mencoba komponen, memilih varian, lalu menyalin kode yang sesuai dengan pilihan mereka.

Pertahankan tata letak, tipografi, dan perilaku tab saat berganti proyek. Sesuaikan isi demo, nama varian, dan contoh kode dengan komponen yang sedang dibuat.

## Mulai di proyek baru

Simpan dokumen ini di folder `docs/` pada repositori. Gunakan instruksi berikut saat meminta desainer atau agen coding membuat halaman baru.

> Baca panduan Preview Komponen Framer di folder docs. Terapkan bagian 01–05 untuk [nama komponen] setelah bagian pengenalan. Gunakan komponen asli dari [lokasi sumber]. Tampilkan [daftar varian] dengan [varian awal] sebagai pilihan pertama. Pertahankan tema otomatis dari color styles proyek. Pastikan kode yang disalin menghasilkan konfigurasi yang sedang ditampilkan. Uji di desktop dan HP.

Contoh konfigurasi untuk galeri foto. Ganti nama properti dengan API yang benar-benar tersedia di proyek.

```json
{
  "component": "GalleryParallax",
  "sourceFile": "GalleryParallax.tsx",
  "defaultView": "Preview",
  "variants": ["Grid", "Floating", "Focus"],
  "defaultVariant": "Floating",
  "themes": ["Auto", "Light", "Dark"],
  "defaultTheme": "Auto",
  "exampleProps": { "speed": 0.6, "tilt": true }
}
```

## 01 · Preview

Buka halaman pada tab **Preview**. Tempatkan demo di tengah bidang polos agar detail komponen mudah terlihat. Gunakan tiga tingkat kontrol berikut.

| Posisi | Isi | Perilaku |
| --- | --- | --- |
| Di atas panel, rata kiri | Ikon mata + Preview, ikon kode + Code | Beralih antara demo dan cuplikan penggunaan. Pertahankan pilihan terakhir. |
| Di dalam panel luar, rata kiri | Varian komponen | Ubah keadaan awal demo. Tandai pilihan dengan garis bawah. |
| Di dalam panel dalam, rata tengah | Auto, Light, Dark | Ubah tema demo saja. Auto mewarisi tema halaman. |

Gunakan garis pemisah tipis dan garis bawah aktif setebal 3 px. Hindari deretan tombol berbentuk pil. Sisakan ruang untuk keadaan terbesar, termasuk menu terbuka, bayangan, dan fokus keyboard.

### Contoh adaptasi

| Komponen | Pilihan varian | Demo awal | Interaksi yang perlu dicoba |
| --- | --- | --- | --- |
| Contact Dock | Closed, Dock, Card | Dock | Arahkan kursor atau ketuk avatar, buka kartu, lalu tutup. |
| Gallery Parallax | Grid, Floating, Focus | Floating | Gulir area demo, lalu ubah kecepatan. |
| Carousel | Flat, Tilt, Lens | Tilt | Geser kartu dan buka detail proyek. |
| Button | Filled, Bordered, Text | Filled | Bandingkan hover, fokus, tekan, dan disabled. |

Baris selain Contact Dock adalah contoh rancangan. Tampilkan hanya pilihan yang didukung implementasi. Jika komponennya hanya punya satu varian, hilangkan baris varian dan gunakan ruangnya untuk demo.

### Sinkronisasi Preview dan Code

Simpan pilihan tampilan, varian, dan tema secara terpisah. Gunakan konfigurasi yang sama untuk merender demo dan menyusun contoh kode. Salin nilai stabil seperti pilihan Card. Abaikan keadaan sesaat seperti posisi kursor atau animasi yang sedang berjalan.

Contoh untuk versi Contact Dock yang menerima properti `initialState` dalam dokumentasi.

```tsx
const [variant, setVariant] = useState<"Closed" | "Dock" | "Card">("Dock")
const props = { initialState: variant, person: "Alex", email: "hello@example.com" }
const demo = <ContactDock key={variant} {...props} />
const snippet = `<ContactDock initialState="${variant}" person="Alex" email="hello@example.com" />`
```

Hubungkan tombol varian ke `setVariant`. Gunakan `key` bila varian hanya dibaca saat komponen pertama kali dirender. Jika komponen mendukung properti terkontrol, perbarui properti itu langsung agar input pengunjung tetap tersimpan.

## 02 · Experience

Tulis tiga penjelasan singkat. Setiap item memiliki garis atas, nomor dua digit, judul, dan satu atau dua kalimat tentang hasil tindakan pengunjung.

| No. | Judul | Contoh teks antarmuka |
| --- | --- | --- |
| 01 | Closed | Hover over the avatar or tap it to reveal the dock. |
| 02 | Dock | Choose an email or social link. Empty links stay hidden. |
| 03 | Card | Open the profile with the arrow. Close it to return to the dock. |

Gunakan tiga kolom pada layar lebar dan satu kolom pada layar sempit. Pertahankan bahasa antarmuka proyek pada semua bagian.

## 03 · Installation

Sediakan kode sumber lengkap yang bisa dipindahkan ke proyek baru. Cantumkan nama file, dependensi, aset yang perlu disediakan, dan langkah pemasangan. Untuk komponen Framer satu file, jelaskan cara membuat file TSX, menempelkan kode, menyimpan, lalu memasukkan komponen dari Assets.

- Letakkan nama file di kiri dan tombol **Copy** di kanan.
- Tampilkan nomor baris dan warna sintaks. Salin string sumber asli tanpa nomor baris atau label antarmuka.
- Gunakan **Expand code** dan **Show less** untuk kode panjang. Copy selalu menyalin seluruh sumber.
- Tampilkan **Copied** selama 2,4 detik setelah penyalinan berhasil. Jika clipboard ditolak, beri pesan yang jelas dan izinkan seleksi manual.
- Gunakan identitas contoh serta warna cadangan. Hindari URL aset privat, ID token proyek asal, kredensial, dan data kontak pribadi dalam kode publik.

## 04 · Usage

Tampilkan satu contoh pemakaian yang bisa dijalankan setelah instalasi. Gunakan nama impor dan properti sesuai berkas sumber. Contoh berikut mengasumsikan kedua file berada di folder yang sama.

```tsx
import ContactDock from "./ContactDock"

export default function Profile() {
  return (
    <ContactDock
      initialState="Dock"
      person="Alex"
      role="Product Designer"
      email="hello@example.com"
    />
  )
}
```

## 05 · Variants

Gunakan kembali daftar varian dari Preview. Setiap pilihan menampilkan satu kalimat tentang kapan varian itu cocok digunakan dan satu cuplikan JSX dengan tombol Copy.

| Varian | Kapan digunakan | JSX |
| --- | --- | --- |
| Closed | Konten halaman perlu ruang maksimal. | `<ContactDock initialState="Closed" />` |
| Dock | Pengunjung perlu langsung memilih kanal kontak. | `<ContactDock initialState="Dock" />` |
| Card | Profil dan tombol pesan perlu langsung terlihat. | `<ContactDock initialState="Card" />` |

Dokumentasi publik berakhir di Variants. Bagian berikutnya adalah acuan implementasi untuk tim.

---

## Spesifikasi visual

Semua ukuran dalam piksel kecuali jika disebutkan lain. Batas 640 px mengacu pada lebar kontainer dokumentasi. Padding luar mengikuti breakpoint halaman di Framer.

| Elemen | Desktop | HP |
| --- | --- | --- |
| Lebar konten | Maksimal 1024, rata tengah | Penuhi lebar yang tersedia |
| Padding luar atas / samping / bawah | 96 / 48 / 120 | 64 / 20 / 80 |
| Jarak antarbagian | 78 | 56 |
| Judul bagian | Inter Medium, 32, tinggi baris 120%, tracking −0,05 em | 26, gaya sama |
| Nomor bagian | Monospace Medium, 12 | Sama |
| Paragraf | Inter Regular, 16, tinggi baris 160%, lebar maksimal 695 | Sama |
| Tab utama / tab dalam | Tinggi 48 / 46, teks 15 | Tinggi sama, teks 13 |
| Ikon tab | Outline 17, jarak ke label 8 | Sama |
| Jarak tab utama ke panel | 20 | 20 |
| Radius panel luar / dalam | 21 / 17, inset 5 | Sama |
| Tinggi area demo Contact Dock | 336 | 300 |
| Jarak antaritem Experience | 38 | 22 |
| Blok kode | Monospace 13, tinggi baris 180%, radius 17 / 13 | Gulir horizontal di dalam blok |
| Tinggi maksimum kode panjang | 356 tertutup, 740 diperluas | Sama |

Untuk galeri atau komponen lebar, sesuaikan tinggi area demo. Pertahankan area sentuh yang nyaman. Jika label tab terlalu panjang, izinkan baris tab bergulir horizontal tanpa membuat seluruh halaman melebar.

### Color styles

Gunakan token semantik Framer dengan pasangan Light dan Dark. Peta berikut memakai warna Contact Dock sebagai titik awal.

| Token | Light | Dark | Fungsi |
| --- | --- | --- | --- |
| `Canvas` | `#FFFFFF` | `#0D0D0D` | Halaman dan bidang demo |
| `Panel` | `#F5F5F7` | `#161617` | Bingkai preview dan kode |
| `Surface` | `#FFFFFF` | `#1D1D1F` | Permukaan komponen |
| `Text` | `#121212` | `#F5F5F5` | Judul, isi, garis aktif |
| `Muted` | `#595959` | `#E8E8E8` | Ikon dan teks pendukung |
| `Divider` | Hitam 8% | Putih 10% | Garis pemisah |

Gunakan token yang sudah ada jika fungsinya sesuai. Atur Light atau Dark manual hanya di dalam demo. Saat kembali ke Auto, hapus penggantian lokal agar perubahan tema situs langsung tercermin.

### Interaksi dan aksesibilitas

- Animasikan garis aktif memakai `scaleX` dan opacity selama 160 ms. Gunakan transisi sekitar 220 ms untuk perubahan keadaan Contact Dock.
- Hormati `prefers-reduced-motion`. Pastikan perpindahan tab tetap jelas tanpa animasi.
- Gunakan tombol dengan `aria-pressed` untuk kelompok pilihan sederhana. Jika memakai pola tab ARIA, dukung navigasi tombol panah dan hubungkan setiap tab ke panelnya.
- Beri fokus keyboard yang terlihat, label untuk tombol ikon, dan `aria-live="polite"` untuk status Copy. Jangan mengandalkan hover saja.

## Checklist sebelum rilis

- [ ] Demo merespons mouse, sentuhan, dan keyboard.
- [ ] Preview → Code → Preview mempertahankan varian terakhir.
- [ ] Auto mengikuti tema situs. Light dan Dark hanya mengubah bidang demo.
- [ ] Uji lebar 320, 390, 768, 1024, dan 1440 px. Periksa varian terbesar.
- [ ] Kode panjang dapat digulir tanpa menggeser halaman.
- [ ] Copy, Expand code, Show less, dan kondisi gagal salin sudah diuji.
- [ ] Sumber dari Installation berhasil dijalankan di proyek kosong bersama contoh Usage.
- [ ] Semua cuplikan Variants memakai properti yang tersedia dan aman dibagikan di GitHub.
