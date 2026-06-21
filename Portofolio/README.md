# Portfolio Website - Renaissance Protocol

Website portofolio modern dengan tema **Cyberpunk Futuristik** yang didesain dengan animasi halus dan profesional.

## 🎨 Fitur Utama

### Animasi & Interaksi
- ✅ **Smooth scroll** di seluruh halaman dengan scroll behavior native
- ✅ **Fade in + Slide up** animasi untuk setiap section saat masuk viewport
- ✅ **Hover effects** responsif dengan glow merah pada semua elemen interaktif
- ✅ **Click animations** - tombol mengecil smooth saat diklik (scale 0.95)
- ✅ **Smooth navigation** - scroll otomatis ke section dengan animasi halus
- ✅ **Active menu indicator** - menu navigasi highlight otomatis sesuai posisi scroll
- ✅ **Card lift effect** - card proyek dan skill terangkat saat hover
- ✅ **Form input animations** - efek fokus elegan dengan glow dan transform
- ✅ **Image loading** - animasi fade in saat gambar dimuat
- ✅ **Skill bar animations** - progress bar ter-animasi saat section visible
- ✅ **Navbar auto-hide** - navigasi tersembunyi saat scroll ke bawah

### Desain Visual
- 🎯 **Futuristik modern** dengan aksen cyberpunk
- 🔴 **Warna dominan**: Hitam (#050505), Abu gelap, Putih, Merah neon (#FF0033)
- ✨ **Glassmorphism** - efek kaca frosted pada card dan panel
- 💫 **Glow effects** - cahaya merah lembut pada hover
- 🎭 **Scanline effect** - efek garis pemindai pada card proyek
- 📱 **Fully responsive** - Desktop, Tablet, Mobile

### Teks Bahasa Indonesia
Semua label dan teks antarmuka telah diterjemahkan ke Bahasa Indonesia:
- **Home** → Beranda
- **About Me** → Tentang Saya
- **Skills** → Keahlian
- **Projects** → Proyek
- **Experience** → Pengalaman
- **Certificates** → Sertifikat
- **Contact** → Kontak
- **Download CV** → Unduh CV
- **Send Message** → Kirim Pesan

## 🚀 Teknologi

- **HTML5** - Struktur semantik
- **TailwindCSS** - Styling utility-first
- **Vanilla JavaScript** - Animasi dan interaksi
- **CSS3** - Animasi kustom dan efek visual
- **Google Fonts** - Inter & JetBrains Mono

## 📂 Struktur File

```
/
├── index.html          # File HTML utama dengan semua section
├── animations.js       # Script animasi dan interaksi (opsional, sudah inline)
└── README.md          # Dokumentasi ini
```

## ⚡ Performa

- **60 FPS animations** - Semua animasi dioptimalkan untuk performa maksimal
- **Hardware acceleration** - Menggunakan `transform` dan `opacity` untuk animasi
- **Lazy loading** - Gambar dimuat saat masuk viewport
- **Smooth scrolling** - Native browser smooth scroll
- **CSS optimizations** - `will-change`, `backface-visibility`, `-webkit-font-smoothing`

## 🎯 Section Website

1. **Beranda (Hero)** - Intro dengan foto profil dan CTA buttons
2. **Tentang Saya** - Deskripsi singkat dengan info status
3. **Keahlian** - Card skills dengan progress bar ter-animasi
4. **Proyek** - Showcase proyek dengan scanline effect
5. **Pengalaman** - Timeline pengalaman kerja
6. **Sertifikat** - Bento grid dengan sertifikat
7. **Kontak** - Form kontak dengan animasi fokus

## 🎨 Kustomisasi

### Mengubah Warna
Edit variabel warna di bagian `tailwind.config`:
```javascript
"cyber-red": "#FF0033",  // Warna merah neon utama
"cyber-black": "#050505", // Background hitam
```

### Mengubah Animasi
Edit di bagian `<style>` atau file `animations.js`:
- Durasi animasi reveal: `.reveal { transition: all 0.9s ... }`
- Kecepatan skill bar: `transition: width 1.5s ...`
- Hover lift effect: `transform: translateY(-12px) scale(1.02)`

## 📱 Responsif

Website fully responsive dengan breakpoint:
- **Desktop**: > 768px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px

## 🔧 Cara Penggunaan

1. Buka file `index.html` di browser
2. Semua animasi akan berjalan otomatis
3. Scroll untuk melihat animasi reveal pada setiap section
4. Hover pada card dan tombol untuk melihat efek interaktif

## 📝 Lisensi

© 2024 NEURAL_LINK_ESTABLISHED. ALL RIGHTS RESERVED.

---

**Dibuat dengan** ❤️ **dan** ⚡ **Kiro AI**
