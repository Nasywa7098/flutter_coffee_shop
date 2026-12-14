# AGENTS.md

## Identitas Proyek
- **Nama Aplikasi:** Aplikasi Pemesanan Kopi (Coffee Shop)
- **Tech Stack:** Flutter (Dart), Firebase Authentication, Cloud Firestore
- **Repository:** https://github.com/Nasywa7098/flutter_coffee_shop

## Struktur Folder
- `lib/models/` : Model data (OrderModel)
- `lib/services/` : Koneksi ke Firebase Auth dan Cloud Firestore
- `lib/pages/` : Halaman antarmuka pengguna (Login, Register, Home/Menu, Form Pesan, Riwayat Pesanan)

## Aturan Workflow AI
1. AI wajib mengikuti siklus: **PLAN -> REVIEW -> EXECUTE -> TEST -> EVALUATE** untuk setiap fitur.
2. AI **dilarang menulis kode program** pada tahap PLAN sebelum rencana disetujui secara eksplisit oleh pengembang.
3. Setiap perubahan kode harus sesuai dengan lingkup rencana yang telah disetujui.

## Standar Kualitas Kode & Validasi
- Semua form input wajib memiliki validasi (tidak boleh kosong, format sesuai, dan batas nilai logis).
- Setiap proses asynchronous ke Firebase wajib dilengkapi loading indicator dan penanganan error (`try-catch`).
- Tampilan harus responsif untuk berbagai ukuran layar perangkat.
