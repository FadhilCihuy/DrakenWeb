# 🌿 SmartSprinkler - Website Proyek Sekolah

Website interaktif untuk proyek SmartSprinkler dengan tema tanaman dan background Minecraft Grassblock.

## ✨ Fitur Utama

### 1. **Navigation Header**
- Menu navigasi responsif: Home, Cara Penggunaan, Mini Game, Tim
- Sticky header yang tetap di atas saat scroll
- Hamburger menu untuk mobile devices
- Smooth scroll ke setiap section

### 2. **Hero Section**
- Background Minecraft Grassblock yang menarik
- Tombol "Buka Sprinkler Control" untuk membuka control panel
- Animasi fade-in dan pulse effect

### 3. **Cara Penggunaan Section**
- 6 step cards dengan instruksi lengkap:
  1. Hubungkan Perangkat
  2. Konfigurasi Sistem
  3. Aktifkan Mode AI
  4. Monitor Real-time
  5. Gunakan Chatbot AI
  6. Nikmati Hasilnya
- Hover effects dan animasi yang smooth
- Layout grid responsif

### 4. **Mini Game: Batu Gunting Kertas**
- Game interaktif Rock Paper Scissors
- Score tracking (Kamu, Komputer, Seri)
- Animasi hasil permainan dengan emoji
- Tombol Reset Skor
- UI menarik dengan tema hijau

### 5. **Tim Section**
- 9 kartu anggota tim dengan foto dan peran
- Hover effects yang menarik
- Avatar placeholder dari ui-avatars.com
- Layout grid responsif

### 6. **Popup Sprinkler Control**
- Jendela popup mengambang untuk control panel
- Iframe yang memuat dashboard dari Netlify
- Tombol tutup dengan animasi
- Backdrop blur effect

### 7. **AI Chatbot**
- Floating chat button di pojok kanan bawah
- Popup chat window dengan UI modern
- Terhubung ke Flask server di Railway
- Pesan sambutan otomatis
- Support Enter key untuk kirim pesan
- Loading indicator saat menunggu response

## 🎨 Design Features

- **Background**: Minecraft Grassblock texture
- **Color Scheme**: Hijau (#4caf50) sebagai warna utama
- **Typography**: Font Poppins dari Google Fonts
- **Animations**: 
  - Fade in/out
  - Slide in/out
  - Pulse effect
  - Bounce effect
  - Hover transitions
- **Effects**:
  - Backdrop blur
  - Box shadows
  - Gradient backgrounds
  - Border animations

## 📱 Responsive Design

Website ini fully responsive untuk semua device:

- **Mobile** (< 480px): Layout 1 kolom, hamburger menu
- **Tablet** (481px - 768px): Layout 2 kolom
- **iPad/Tablet Besar** (769px - 1024px): Layout 2-3 kolom
- **Laptop/Desktop** (> 1024px): Layout 3-4 kolom

### Breakpoints:
- `@media (max-width: 480px)` - Mobile phones
- `@media (max-width: 768px)` - Tablets
- `@media (min-width: 769px) and (max-width: 1024px)` - iPad
- `@media (min-width: 1025px)` - Desktop

## 🚀 Cara Menggunakan

### 1. Buka Website
Cukup buka file `index.html` di browser modern (Chrome, Firefox, Safari, Edge).

### 2. Navigasi
- Klik menu di header untuk navigasi cepat
- Scroll untuk menjelajahi semua section
- Semua navigasi menggunakan smooth scroll

### 3. Fitur Interaktif

#### Sprinkler Control Panel:
1. Klik tombol "Buka Sprinkler Control"
2. Popup akan muncul dengan control panel
3. Klik "Tutup" atau klik di luar popup untuk menutup

#### Mini Game:
1. Scroll ke section "Mini Game"
2. Klik salah satu pilihan: Batu, Kertas, atau Gunting
3. Lihat hasil permainan dan skor terupdate
4. Klik "Reset Skor" untuk mulai dari awal

#### AI Chatbot:
1. Klik tombol chat (💬) di pojok kanan bawah
2. Ketik pertanyaan tentang sprinkler atau tanaman
3. Tekan Enter atau klik "Kirim"
4. AI akan merespons dari Flask server

## 🔧 Teknologi

- **HTML5**: Struktur website
- **CSS3**: Styling dan animasi
- **JavaScript (Vanilla)**: Interaktivitas dan logic
- **Google Fonts**: Typography (Poppins)
- **Flask API**: Backend untuk AI chatbot (Railway)
- **Netlify**: Hosting untuk sprinkler control panel

## 🌐 API Endpoints

### Flask Server (Railway)
- **URL**: `https://sprinklerautomatic-production.up.railway.app`
- **Endpoint**: `POST /`
- **Request Body**:
  ```json
  {
    "message": "Pertanyaan user",
    "session_id": "user_timestamp"
  }
  ```
- **Response**:
  ```json
  {
    "reply": "Jawaban dari AI"
  }
  ```

### Sprinkler Control Panel (Netlify)
- **URL**: `https://sprinklercontrolpanel.netlify.app`
- Dimuat dalam iframe popup

## 📁 Struktur File

```
/vercel/sandbox/
├── index.html          # File utama (HTML + CSS + JS inline)
├── app.py             # Flask server (existing)
├── requirements.txt   # Python dependencies (existing)
├── Procfile          # Deployment config (existing)
└── README.md         # Dokumentasi ini
```

## 🎯 Fitur Unggulan

1. **Single File**: Semua kode (HTML, CSS, JS) dalam 1 file untuk kemudahan
2. **No Dependencies**: Tidak perlu install library eksternal
3. **Offline Ready**: Bisa dibuka tanpa internet (kecuali chatbot dan control panel)
4. **Fast Loading**: Optimized untuk loading cepat
5. **Cross-browser**: Compatible dengan semua browser modern
6. **Touch Friendly**: Optimized untuk touch devices

## 👥 Tim Proyek

- **Fadhil** - Web Developer & Engineer
- **Bu Dewi** - Fasilitator
- **Miss Sara** - Assistant Fasilitator
- **Adshila** - Team Leader & Miniatur
- **Diva** - Miniatur & Banner
- **Kayla** - Money Management
- **Ruzain** - Editor Video
- **Fitra** - Engineer
- **Yovan** - Engineer

## 📝 Catatan

- Error 404 pada console untuk gambar tim adalah normal karena menggunakan placeholder dari ui-avatars.com
- Chatbot memerlukan koneksi internet dan Flask server aktif di Railway
- Control panel memerlukan koneksi internet untuk memuat dari Netlify

## 🎓 Proyek Sekolah

Website ini dibuat untuk proyek sekolah tentang sistem penyiraman tanaman otomatis menggunakan AI dan IoT.

---

**© 2025 SmartSprinkler Project | Dibuat dengan ❤️ untuk Proyek Sekolah**
