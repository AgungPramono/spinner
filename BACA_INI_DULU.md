# 🎡 SPINNER UNDIAN HADIAH - Vue 3 + Vite

Selamat! Project Vue.js + Vite untuk aplikasi spinner undian hadiah sudah siap digunakan.

## 📥 Apa yang Anda Terima

Folder `spinner-app/` berisi project lengkap production-ready dengan:

✅ Spinner canvas **500x500px** (jauh lebih besar dari versi sebelumnya)
✅ **Hide UI panel** - tombol toggle untuk fullscreen spinner  
✅ **Result dialog** dengan opsi "Keluarkan dari Daftar"
✅ Animasi confetti saat pemenang diumumkan
✅ Import massal peserta
✅ Dark theme yang eye-catching
✅ Responsive design (desktop → mobile)
✅ Zero deployment issues (pure HTML/CSS/JS/Vue)

---

## 🚀 Quick Start (3 Langkah)

### 1️⃣ Install Dependencies
```bash
cd spinner-app
npm install
```
(First time hanya ~2 menit, download Vue 3 + Vite)

### 2️⃣ Jalankan Dev Server
```bash
npm run dev
```

Akan buka browser otomatis ke `http://localhost:5173`

### 3️⃣ Test dan Deploy
- Buka aplikasi, test spin
- Klik "Sembunyikan UI" untuk fullscreen
- Saat ready, jalankan `npm run build`
- Upload folder `dist/` ke Netlify/Vercel/server

**That's it!** 🎉

---

## 📖 Dokumentasi

Baca dalam urutan ini:

1. **SETUP.md** ← Start here untuk instalasi + basic usage
2. **README.md** ← Dokumentasi lengkap dengan tips dan tricks
3. **PROJECT_SUMMARY.md** ← Technical overview dan customization

---

## 📂 File Structure

```
spinner-app/
├── src/
│   ├── App.vue                        ← State management, layout utama
│   ├── components/
│   │   ├── SpinnerWheel.vue          ← Canvas 500x500px spinner
│   │   ├── EntryPanel.vue            ← Input & bulk import
│   │   └── ResultDialog.vue          ← Modal pemenang + hapus button
│   └── main.js                       ← Entry point
├── index.html                        ← Template HTML
├── vite.config.js                    ← Vite configuration
├── package.json                      ← Dependencies
├── SETUP.md                          ← Quick start (BACA INI DULU!)
├── README.md                         ← Full documentation
└── PROJECT_SUMMARY.md                ← Technical details
```

---

## ✨ Fitur Utama

### Spinner Besar
- Canvas 500x500px (bisa di-customize ke 400-800px)
- 15 warna berbeda untuk slice/peserta
- Animasi smooth 3.5-5 detik
- Pointer indicator kuning
- Center button untuk mudah di-tap saat event ramai

### Hide UI Panel
- Tombol "Sembunyikan UI" di header
- Spinner jadi fullscreen untuk projector
- Panel input tetap bisa di-toggle
- Ideal untuk event pameran/undian hadiah

### Result Dialog
- Modal pemenang dengan border kuning
- Dua button:
  - **Tutup** → close dialog, siap spin berikutnya
  - **Keluarkan dari Daftar** → delete pemenang (undian tanpa pengembalian)
- Informasi sisa peserta

### Manajemen Peserta
- Tambah manual satu per satu
- Import massal dari Excel/Google Sheets (copy-paste)
- Hapus peserta individual atau semua
- List dengan warna indikator

---

## 🎯 Fitur untuk Event

| Situasi | Cara |
|---------|------|
| **Tambah peserta banyak** | Import massal (CTRL+C dari Excel, paste, Import) |
| **Fullscreen untuk projector** | Klik "Sembunyikan UI" di header |
| **Undian tanpa pengembalian** | Klik "Keluarkan dari Daftar" di result dialog |
| **Change tampilan** | Edit warna di COLORS array (lihat README) |
| **Ubah ukuran spinner** | Change width/height canvas (lihat README) |

---

## 🔧 Customize Sebelum Event

Edit `src/App.vue` untuk pre-populate peserta:

```javascript
const entries = reactive([
  'Peserta 1',
  'Peserta 2',
  'Peserta 3',
  // ... tambah nama peserta awal di sini
])
```

Lihat **README.md** untuk customize warna, ukuran, durasi, dll.

---

## 📦 Deploy (Production)

### Opsi 1: Netlify (Recommended)
1. Push project ke GitHub
2. Connect ke Netlify
3. Deploy (auto!)

### Opsi 2: Vercel
1. Import dari GitHub
2. Click Deploy
3. Done!

### Opsi 3: Web Server Sendiri
```bash
npm run build
# Upload folder dist/ ke server
```

Lihat **README.md** untuk detail deployment.

---

## ❓ FAQ

**Q: Butuh Node.js version berapa?**  
A: Node 16+. Cek dengan `node --version`

**Q: Bisa main di mobile?**  
A: Yes! Responsive design support touch input

**Q: Bisa custom warna spinner?**  
A: Yes! Edit COLORS array di component (lihat README)

**Q: Bisa simpan history pemenang?**  
A: Belum built-in, tapi bisa add localStorage (lihat README)

**Q: Build size berapa?**  
A: ~35KB gzipped. Cukup ringan!

**Q: Bisa add sound?**  
A: Yes! Bisa add Web Audio API (lihat README untuk tips)

---

## 🎓 Next Steps

1. ✅ Baca **SETUP.md** untuk instalasi
2. ✅ Jalankan `npm install && npm run dev`
3. ✅ Test aplikasi di browser
4. ✅ Edit peserta awal di `src/App.vue` jika perlu
5. ✅ Test fullscreen mode (klik "Sembunyikan UI")
6. ✅ Build dengan `npm run build` saat siap
7. ✅ Deploy ke Netlify/Vercel atau server Anda

---

## 💡 Tips

- **Test dulu 10-15 menit sebelum event** untuk memastikan semua work
- **Pre-add peserta** jika dari panitia ada list
- **Fullscreen mode** saat display di projector
- **Battery backup** jika outdoor
- Bisa loop undian sampai semua peserta habis (pakai "Keluarkan dari Daftar")

---

## 🚨 Troubleshooting

**Port 5173 sudah terpakai?**
```bash
npm run dev -- --port 5174
```

**Error saat install?**
```bash
rm -rf node_modules
npm install
```

**Spinner tidak muncul?**
- Buka DevTools (F12)
- Check console untuk error
- Refresh page (CTRL+R)

Lihat **README.md** untuk troubleshooting lengkap.

---

## 📞 Support

Jika ada pertanyaan:
1. Baca dokumentasi (SETUP.md, README.md)
2. Check console untuk error messages
3. Lihat `PROJECT_SUMMARY.md` untuk technical details

---

## 🎉 Selamat!

Project siap digunakan untuk event Anda. Semoga undian hadiah-nya meriah!

**👉 Start dengan membaca SETUP.md di folder spinner-app/**

---

**Dibuat dengan ❤️ untuk membuat undian Anda spesial!**

---

### Files Include:

- ✅ Complete Vue 3 project structure
- ✅ Production-ready components
- ✅ Vite configuration
- ✅ Documentation (SETUP.md, README.md, PROJECT_SUMMARY.md)
- ✅ Git setup (.gitignore)
- ✅ Environment template (.env.example)

Ready to deploy! 🚀
