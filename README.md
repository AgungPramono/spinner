# 🎡 Spinner Undian Hadiah - Vue 3 + Vite

Aplikasi spinner interaktif untuk undian hadiah di pameran atau event dengan UI yang menarik dan responsif.

## 🎯 Fitur Utama

- **Spinner Berukuran Besar** (500x500px) dengan animasi smooth
  - Physics-based easing (ease-out quartic)
  - Pointer indicator untuk pemenang
  - Center button untuk kemudahan akses di keramaian

- **Manajemen Peserta Fleksibel**
  - Tambah peserta satu per satu
  - Import massal (copy-paste dari spreadsheet)
  - Hapus peserta individual atau semua
  - List peserta dengan warna indikator

- **Hide/Show UI**
  - Tombol toggle di header untuk sembunyikan panel kontrol
  - Ideal untuk fullscreen display/projector
  - Transisi smooth dengan Teleport Vue

- **Result Dialog dengan Opsi Hapus**
  - Popup pemenang dengan animasi popIn
  - Tombol "Keluarkan dari Daftar" untuk undian tanpa pengembalian
  - Informasi sisa peserta
  - Backdrop blur effect

- **Visual Menarik**
  - Gradient background dengan dark theme
  - Glow effects pada spinner dan buttons
  - Confetti animation saat pemenang diumumkan
  - Responsive design untuk berbagai ukuran layar

## 📋 Tech Stack

- **Framework**: Vue 3 (Composition API)
- **Build Tool**: Vite
- **Styling**: Scoped CSS dengan CSS Variables
- **Canvas**: Native Canvas API untuk spinner wheel
- **No Dependencies**: Hanya Vue 3, tanpa library tambahan

## 🚀 Quick Start

### Prerequisites
- Node.js >= 16
- npm atau yarn

### Installation

```bash
# Clone atau extract project
cd spinner-app

# Install dependencies
npm install

# Run development server
npm run dev
```

Server akan berjalan di `http://localhost:5173`

### Build untuk Production

```bash
npm run build
```

Output akan ada di folder `dist/` - siap di-deploy.

## 📖 Cara Menggunakan

### 1. Tambah Peserta
- **Manual**: Ketik nama di input box dan tekan Enter atau klik tombol +
- **Massal**: Paste list nama (satu per baris) di textarea, klik Import

### 2. Jalankan Undian
- Klik tombol **"Putar Sekarang!"** atau tombol besar di tengah spinner
- Tunggu animasi selesai (~3-5 detik)
- Dialog pemenang akan muncul dengan konfeti

### 3. Opsi Pemenang
- **Tutup**: Menutup dialog, siap untuk undian berikutnya
- **Keluarkan dari Daftar**: Hapus pemenang dari daftar (untuk undian tanpa pengembalian)

### 4. Hide UI
- Klik tombol **"Sembunyikan UI"** di header untuk fullscreen spinner
- Cocok untuk display di projector atau layar besar
- Klik tombol toggle lagi untuk menampilkan panel kontrol

## 🎨 Customization

### Warna Spinner
Edit array `COLORS` di file:
- `src/App.vue` (untuk confetti colors)
- `src/components/SpinnerWheel.vue` (untuk slice colors)
- `src/components/EntryPanel.vue` (untuk dot colors)

```javascript
const COLORS = [
  '#e63946', '#457b9d', '#2a9d8f', '#e9c46a', '#f4a261',
  '#6a4c93', '#1982c4', '#8ac926', '#ff595e', '#6a0572',
  '#0077b6', '#80b918', '#f72585', '#4361ee', '#fb8500'
]
```

### Ukuran Spinner
Di `SpinnerWheel.vue`:
```html
<canvas
  ref="wheelCanvas"
  width="500"    <!-- Ubah ke ukuran yang diinginkan -->
  height="500"
></canvas>
```

### Durasi Animasi Spin
Di `src/components/SpinnerWheel.vue`, method `toggleSpin()`:
```javascript
const duration = 3500 + Math.random() * 1500  // Total 3.5-5 detik
```

## 📁 Project Structure

```
spinner-app/
├── src/
│   ├── components/
│   │   ├── SpinnerWheel.vue      # Komponen canvas spinner
│   │   ├── EntryPanel.vue        # Panel manajemen peserta
│   │   └── ResultDialog.vue      # Dialog hasil undian
│   ├── App.vue                   # Root component, state management
│   └── main.js                   # Entry point
├── index.html                    # HTML template
├── vite.config.js               # Konfigurasi Vite
├── package.json                 # Dependencies
└── README.md                     # Dokumentasi (file ini)
```

## 🔧 Development Notes

### State Management
State utama dikelola di `App.vue` dengan `reactive()` dan `ref()` dari Composition API:
- `entries` - list peserta
- `showUI` - toggle panel kontrol
- `spinning` - status spinning
- `showResult` - toggle dialog pemenang
- `winner` - nama pemenang saat ini

### Event Flow
1. User klik tombol spin
2. `SpinnerWheel` emit `spin-start` event
3. Canvas animation berjalan
4. Setelah selesai, emit `spin-end` dengan index pemenang
5. App menyimpan pemenang dan trigger `ResultDialog`
6. User bisa close atau remove winner

### Confetti Animation
- 150 particles dengan random velocity dan rotation
- Gravity effect (vy += 0.08)
- Fade out effect saat mendekati bottom
- Auto-cleanup setelah semua particles habis

### Canvas Optimization
- Draw hanya saat ada perubahan (pada mount dan saat entries berubah)
- Circle arc untuk slices menggantikan full circle untuk performa
- Text truncation untuk nama panjang

## 🎯 Tips untuk Event

1. **Pre-populate peserta**: Edit array default di `App.vue` sebelum event
2. **Fullscreen mode**: Klik "Sembunyikan UI" saat tampilan di projector
3. **Peserta banyak (>20)**: Ukuran font otomatis mengecil di spinner
4. **Aman untuk mobile**: Design responsif berfungsi baik di tablet/phone
5. **Loop undian**: Bisa terus spin hingga semua peserta habis

## 🐛 Troubleshooting

**Problem**: Spinner tidak muncul
- Pastikan `<canvas>` element ter-render
- Check browser console untuk error

**Problem**: Nama terpotong di spinner
- Otomatis di-truncate jika terlalu panjang
- Gunakan nama pendek atau nickname

**Problem**: Confetti tidak muncul
- Check browser console untuk error
- Canvas z-index harus > dialog overlay

## 📦 Deployment

### Ke Static Host (Netlify, Vercel, GitHub Pages)
```bash
npm run build
# Upload folder dist/ ke host
```

### Docker (Optional)
```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
RUN npm install -g serve
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["serve", "-s", "dist", "-l", "3000"]
```

## 📄 License

MIT

---

**Dibuat dengan ❤️ untuk undian hadiah yang meriah!**
