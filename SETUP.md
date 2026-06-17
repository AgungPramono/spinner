# 🚀 Setup Guide - Spinner Undian Hadiah

## Instalasi Cepat (3 menit)

### Step 1: Install Dependencies
```bash
cd spinner-app
npm install
```

Ini akan download Vue 3 dan Vite (~150-200MB).

### Step 2: Jalankan Dev Server
```bash
npm run dev
```

Output:
```
  VITE v5.0.0  ready in 234 ms

  ➜  Local:   http://localhost:5173/
  ➜  press h + enter to show help
```

Browser otomatis membuka http://localhost:5173

### Step 3: Test
- Klik input, tambah nama peserta
- Klik "Putar Sekarang!"
- Spinner berputar, lihat dialog pemenang
- Done! ✅

---

## Build untuk Production

```bash
npm run build
```

Akan generate folder `dist/` yang siap di-deploy:
- Bisa upload ke Netlify, Vercel, GitHub Pages
- Bisa host di web server biasa (Apache, Nginx)
- Single Page App, no backend needed

---

## File Structure yang Penting

```
spinner-app/
├── src/
│   ├── App.vue                      ← State management, layout
│   ├── components/
│   │   ├── SpinnerWheel.vue        ← Canvas spinner (500x500)
│   │   ├── EntryPanel.vue          ← Input peserta
│   │   └── ResultDialog.vue        ← Dialog pemenang + tombol hapus
│   └── main.js
├── index.html
├── vite.config.js
└── package.json
```

---

## Customize Sebelum Event

### 1. Pre-populate Peserta Awal
Edit `src/App.vue`:
```javascript
const entries = reactive([
  'Peserta 1',
  'Peserta 2',
  'Peserta 3',
  // ... tambah sesuai kebutuhan
])
```

### 2. Ubah Warna
Di ketiga file komponen, cari array `COLORS` dan ubah hex values:
```javascript
const COLORS = [
  '#yourColor1',
  '#yourColor2',
  // ...
]
```

### 3. Ubah Ukuran Spinner
Di `src/components/SpinnerWheel.vue`:
```html
<canvas
  ref="wheelCanvas"
  width="600"    ← Ubah ke 400-800px sesuai kebutuhan
  height="600"
></canvas>
```

---

## Fitur yang Sudah Ada

✅ **Spinner canvas 500x500** dengan animasi smooth
✅ **Tambah peserta** manual atau import massal
✅ **Hide UI** - fullscreen spinner untuk projector
✅ **Result dialog** dengan tombol "Keluarkan dari Daftar"
✅ **Confetti animation** saat pemenang diumumkan
✅ **Responsive design** - bekerja di desktop, tablet, mobile
✅ **Dark theme** yang eye-catching

---

## Tombol & Kontrol

| Tombol | Fungsi |
|--------|--------|
| **Input + tombol +** | Tambah peserta satu per satu |
| **Import** | Paste list nama ke textarea |
| **Hapus Semua** | Clear semua peserta (confirm) |
| **Putar Sekarang** | Start spin animation |
| **Sembunyikan UI** | Toggle panel (fullscreen spinner) |
| **Tutup** | Close result dialog |
| **Keluarkan dari Daftar** | Delete pemenang, siap spin berikutnya |

---

## Troubleshooting

### Error: "Cannot find module 'vue'"
```bash
npm install
```

### Port 5173 sudah terpakai
Edit `vite.config.js`:
```javascript
server: {
  port: 5174,  // atau port lain yang available
  open: true
}
```

### Spinner canvas kosong
- Check browser DevTools (F12) untuk error
- Pastikan width/height property di canvas benar

### Build gagal
```bash
rm -rf node_modules
npm install
npm run build
```

---

## Deploy ke Production

### Netlify (Recommended)
1. Push ke GitHub
2. Connect repo ke Netlify
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Done! Auto-deployed di setiap push

### Vercel
1. Import project dari GitHub
2. Vercel auto-detect sebagai Vue app
3. Click Deploy
4. Instant production URL

### Manual (VPS/Server)
```bash
# Di local
npm run build

# Upload dist/ folder ke server
scp -r dist/* user@server:/var/www/spinner-app/

# Di server, gunakan web server (Nginx/Apache)
# Pastikan root pointing ke dist folder
```

---

## Tips Event

1. **Test dulu** 10-15 menit sebelum event
2. **Pre-add peserta** jika ada list dari panitia
3. **Fullscreen mode** (`Sembunyikan UI`) saat display di projector
4. **Battery backup** jika di outdoor
5. **Sound** - bisa add background music via browser audio (pro tip)

---

**Sukses untuk eventnya! 🎉**
