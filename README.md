# 📦 GudangKu — Sistem Manajemen Stok Gudang

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<p align="center">
  <b>Aplikasi manajemen stok gudang berbasis web yang modern dan mudah digunakan</b>
</p>

---

## ✨ Fitur Utama

| Fitur | Keterangan |
|-------|------------|
| 📊 **Dashboard Real-time** | Monitoring stok dengan statistik visual |
| ➕ **CRUD Lengkap** | Tambah, Lihat, Edit, dan Hapus data barang |
| 🔍 **Pencarian Cerdas** | Filter barang berdasarkan nama atau kode |
| 🏷️ **Kategori Barang** | Pengelompokan barang per kategori |
| ⚠️ **Alert Stok** | Notifikasi otomatis untuk stok menipis & kedaluwarsa |
| 📈 **Riwayat Aktivitas** | Tracking perubahan data (add, edit, delete) |
| 💾 **Penyimpanan Lokal** | Data tersimpan di browser dengan localStorage |
| 📱 **Responsive Design** | Tampilan optimal di desktop & mobile |

---

## 🎨 Demo

```
📦 Dashboard Overview
┌─────────────────────────────────────────┐
│  📊 Total Barang    ✅ Stok Aman        │
│     150              120                │
│                                         │
│  ⚠️ Stok Menipis    🔴 Kedaluwarsa      │
│     20               10                 │
└─────────────────────────────────────────┘
```

---

## 🗂️ Struktur Proyek

```
sts-crud/
├── 📄 index.html              # Halaman Dashboard
├── 📄 readme.md               # Dokumentasi proyek
├── 📁 pages/
│   ├── 📄 data-stok.html      # Halaman Data Stok
│   ├── 📄 riwayat.html        # Halaman Riwayat Aktivitas
│   └── 📄 pengaturan.html     # Halaman Pengaturan
├── 📁 css/
│   └── 🎨 style.css           # Stylesheet utama
└── 📁 js/
    └── ⚡ script.js           # Logika aplikasi (CRUD, DOM, Storage)
```

---

## 🚀 Cara Menjalankan

### Metode 1: Buka Langsung
1. Clone atau download repository ini
2. Buka file `index.html` di browser favorit Anda
3. Selesai! 🎉

### Metode 2: Live Server (Recommended)
```bash
# Install Live Server extension di VS Code
# Klik kanan pada index.html → "Open with Live Server"
```

---

## 📋 Data Barang

Setiap barang memiliki struktur data sebagai berikut:

| Properti | Tipe | Contoh | Keterangan |
|----------|------|--------|------------|
| `id` | string | `"123456"` | ID unik (auto-generate) |
| `code` | string | `"BRG-001"` | Kode barang |
| `name` | string | `"Beras Premium"` | Nama barang |
| `category` | string | `"Bahan Pokok"` | Kategori barang |
| `quantity` | number | `50` | Jumlah stok |
| `unit` | string | `"Kg"` | Satuan (Kg, Liter, Pcs, dll) |
| `expiry` | string | `"2026-12-31"` | Tanggal kedaluwarsa |

---

## 🔧 Status Stok

Aplikasi secara otomatis mengkategorikan status barang:

| Status | Kondisi | Badge |
|--------|---------|-------|
| 🟢 **Aman** | Stok > 10 dan > 7 hari kedaluwarsa | `badge aman` |
| 🟡 **Stok Menipis** | Stok ≤ 10 | `badge menipis` |
| 🔴 **Kedaluwarsa** | ≤ 7 hari menuju kedaluwarsa | `badge kedaluwarsa` |

---

## 🛠️ Teknologi

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Storage:** localStorage API
- **Icons:** Phosphor Icons
- **Fonts:** Google Fonts (Inter)

---

## 📝 Catatan Penting

> ⚠️ **Data Storage**
> - Aplikasi menggunakan `localStorage` browser
> - Data tetap tersimpan meskipun halaman di-refresh
> - Data akan hilang jika browser cache/storage dihapus
> - Tidak memerlukan server atau database eksternal

---

## 🤝 Kontribusi

Kontribusi sangat diterima! Langkah-langkah:

1. Fork repository ini
2. Buat branch fitur (`git checkout -b fitur-anda`)
3. Commit perubahan (`git commit -m 'Menambahkan fitur'`)
4. Push ke branch (`git push origin fitur-anda`)
5. Buat Pull Request

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah [MIT License](LICENSE)

---

<p align="center">
  Dibuat dengan ❤️ untuk manajemen stok gudang yang lebih baik
</p>

<p align="center">
  <sub>© 2024 GudangKu — Sistem Manajemen Stok</sub>
</p>
